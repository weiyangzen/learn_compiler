# Research: sources/bpf-next/drivers/video/fbdev/riva/riva_hw.h

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/riva_hw.h`
Purpose: central hardware ABI/header for the RIVA backend. It defines MMIO helpers, architecture constants, FIFO object layouts, hardware-instance/state structs, and the FIFO wait macro.

Important symbols/configuration:
- Raw access macros: `NV_WR08/16/32`, `NV_RD08/16/32`, `VGA_WR08`, `VGA_RD08`.
- Architecture IDs: `NV_ARCH_03`, `NV_ARCH_04`, `NV_ARCH_10`, `NV_ARCH_20`, `NV_ARCH_30`.
- FIFO object structs such as `RivaRop`, `RivaPattern`, `RivaClip`, `RivaBitmap`, `RivaScreenBlt`.
- Core ABI structs: `RIVA_HW_INST`, `RIVA_HW_STATE`.
- `RIVA_FIFO_FREE()` busy-wait macro.

Dependencies:
- Linux I/O primitives via `<asm/io.h>`.
- Used by essentially every RIVA source file in this subset.

Integration role:
- Defines the shared binary/layout contract between the OS-facing driver (`fbdev.c`) and the chipset backend (`riva_hw.c`).
- Encodes endianness-sensitive FIFO structure layouts.

Risks:
- Uses `__raw_*` accesses for 32-bit MMIO; ordering/synchronization is left to callers and ad hoc `mb()` calls.
- `RIVA_FIFO_FREE()` can spin forever if FIFO state stops advancing.
- Header redefines `NULL` and custom `Bool`, reflecting old portability baggage.

Study notes:
- Understanding `RIVA_HW_INST` is key: it bundles both register windows and function pointers, so it is effectively the driver’s runtime hardware object.
