# Research: sources/bpf-next/drivers/nfc/st95hf/spi.h

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/nfc/st95hf/spi.h`
Header for the ST95HF SPI transport layer. It defines the wire-level basic commands, sync/async request type, SPI context, and exported helper prototypes.

Important symbols/configuration:
- Basic opcodes: `ST95HF_COMMAND_SEND`, `ST95HF_COMMAND_RESET`, `ST95HF_COMMAND_RECEIVE`.
- `struct st95hf_spi_context` contains `req_issync`, `spidev`, completion, and SPI mutex.
- `enum req_type { SYNC, ASYNC }`.

Dependencies/integration:
- Included by both ST95HF transport and core logic.
- Exposes the contract that sync requests are IRQ-completed through `done`.

Risks:
- Header shows that sync/asynchronous behavior is stateful in shared context; misuse would break concurrency semantics.

Study notes:
- This file is the narrow ABI between controller logic and transport logic.
