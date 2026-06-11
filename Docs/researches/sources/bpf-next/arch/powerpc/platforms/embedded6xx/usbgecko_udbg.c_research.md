# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/usbgecko_udbg.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/usbgecko_udbg.c`
Purpose: USB Gecko debug console backend over Nintendo EXI bus, supporting both early and normal `udbg`.

Important symbols/configuration: EXI register protocol constants, transaction engine `ug_io_transaction()`, adapter detection, FIFO-ready polling, character send/receive hooks, DT probe of `"nintendo,flipper-exi"`, and early-debug initialization under `CONFIG_PPC_EARLY_DEBUG_USBGECKO`.

Dependencies: EXI MMIO, OF mapping, `udbg` hooks, fixmap/BAT setup for early boot.

Integration role: enables low-level serial-style debug on GameCube/Wii even before full drivers exist.

Risks: busy-wait polling with fixed retry counts can drop characters silently. EXI protocol is hard-coded and assumes specific slot geometry. Early debug path depends on BAT mappings matching assembly setup.

Study notes: notable split between `ug_udbg_init()` for normal boot and `udbg_init_usbgecko()` for pre-MMU early boot continuity.
