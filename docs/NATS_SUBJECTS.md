# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-vision-core.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-vision-core.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-vision-core.state.mcp.create` - Criação de novo MCP
- `mcp-vision-core.state.mcp.update` - Atualização de MCP existente
- `mcp-vision-core.state.mcp.delete` - Exclusão de MCP
- `mcp-vision-core.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-vision-core.state.events.>` - Todos os eventos de estado
- `mcp-vision-core.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-vision-core.state.events.template` - Eventos relacionados a templates
- `mcp-vision-core.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-vision-core.state.cache.invalidate` - Invalidação de cache
- `mcp-vision-core.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-vision-core.mcp.generate` - Geração de projeto MCP
- `mcp-vision-core.mcp.validate` - Validação de projeto MCP
- `mcp-vision-core.mcp.deploy` - Deploy de projeto MCP
- `mcp-vision-core.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-vision-core.mcp.handlers.>` - Todos os handlers MCP
- `mcp-vision-core.mcp.handlers.tools` - Handlers de tools
- `mcp-vision-core.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-vision-core.ai.chat` - Requisições de chat
- `mcp-vision-core.ai.rag` - Operações de RAG
- `mcp-vision-core.ai.memory` - Operações de memória
- `mcp-vision-core.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-vision-core.ai.models.>` - Operações com modelos
- `mcp-vision-core.ai.models.load` - Carregamento de modelo
- `mcp-vision-core.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-vision-core.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-vision-core.infrastructure.storage.>` - Operações de storage
- `mcp-vision-core.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-vision-core.services.orchestration.>` - Operações de orquestração
- `mcp-vision-core.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-vision-core.monitoring.metrics.>` - Publicação de métricas
- `mcp-vision-core.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-vision-core.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-vision-core.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-vision-core.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-vision-core.<componente>.<evento>` ou `mcp-vision-core.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-vision-core-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-vision-core.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-vision-core.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-vision-core.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-vision-core.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

