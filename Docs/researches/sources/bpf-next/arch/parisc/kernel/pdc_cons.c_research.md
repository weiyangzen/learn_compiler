# Research: sources/bpf-next/arch/parisc/kernel/pdc_cons.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/pdc_cons.c`
- Purpose: early console backend using PDC firmware for boot-time output, with optional KGDB polling support.
- Important symbols/configuration: `pdc_console_write`, `pdc_earlycon_setup`, and KGDB hooks `kgdb_pdc_read_char` / `kgdb_pdc_write_char` under `CONFIG_KGDB`. Registered via `EARLYCON_DECLARE(pdc, pdc_earlycon_setup)`.
- Dependencies: PDC IODC helpers (`pdc_iodc_print`, `pdc_iodc_getc`), `PAGE0` firmware data, console/earlycon core, and KGDB infrastructure.
- Integration role: provides very early text output before regular console drivers are ready. It also mirrors console configuration from `mem_cons` to `mem_kbd` on duplex firmware setups.
- Risks: write path loops until firmware reports all bytes written; console behavior depends on firmware correctness and `PAGE0` contents; KGDB write is intentionally a no-op, so only input polling is active here.
- Study notes: this is a minimal firmware bridge, not a full tty driver. The duplex console-to-keyboard structure copy is an easy detail to miss.
