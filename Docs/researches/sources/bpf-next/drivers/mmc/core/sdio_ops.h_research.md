# Research: sources/bpf-next/drivers/mmc/core/sdio_ops.h

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_ops.h`
Purpose: declarations for SDIO low-level ops plus a small opcode-classification helper. Important symbols: transport prototypes and `sdio_is_io_busy()`. Dependencies: SDIO opcode constants from `<linux/mmc/sdio.h>`. Integration role: shared by core SDIO logic, IRQ handling, CIS parsing, and client I/O wrappers. Risks: `sdio_is_io_busy()` encodes policy that CMD52 to `ABORT`/`SUSPEND` is not considered busy, so callers must match that assumption. Study notes: this header exposes only the primitive layer, not the higher-level client-driver API from `sdio_io.c`.
