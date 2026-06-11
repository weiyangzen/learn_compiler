# Research: sources/bpf-next/drivers/s390/cio/qdio_debug.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/qdio_debug.h`
- Purpose: debug macro/header layer for QDIO.
- Important symbols: `DBF_EVENT`, `DBF_ERROR`, `DBF_DEV_EVENT`, `DBF_HEX`, `DBF_DEV_HEX`, plus init/shutdown prototypes.
- Dependencies: s390 debug APIs and `struct qdio_irq`.
- Integration role: centralizes formatted debug logging used throughout QDIO code.
- Risks: macros format into fixed 32-byte buffers, so messages are intentionally truncated.
- Study notes: `DBF_DEV_EVENT` is level-gated per-device debug area; setup/error channels are global.
