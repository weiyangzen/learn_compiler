# Research: sources/bpf-next/drivers/thunderbolt/dma_port.h

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/dma_port.h`
- Purpose: public interface for DMA mailbox-backed flash/control operations.
- Important symbols/config:
  - `DMA_PORT_CSS_ADDRESS` and `DMA_PORT_CSS_MAX_SIZE` define the special CSS header write area/limit.
  - Opaque `struct tb_dma_port` plus alloc/free/read/write/auth/power-cycle entry points.
- Dependencies: includes `tb.h`; concrete implementation lives in `dma_port.c`.
- Integration role: header consumed by switch/NVM/DROM code to access flash and power/auth operations without exposing mailbox internals.
- Risks: the API exposes raw flash offsets and buffer sizes; correctness depends on caller-level address discipline.
- Study notes: this file is the contract boundary; implementation details like port discovery and status decoding stay private.
