# Research: sources/bpf-next/arch/m68k/sun3x/prom.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3x/prom.c`
Purpose: Sun-3x PROM access/setup, halt/reboot handling, optional debug console, and a small compatibility shim for PROM-like functions. Important symbols are `sun3x_prom_init`, `sun3x_reboot`, `prom_halt`, `prom_get_idprom`, and early param `debug=prom`; dependencies include fixed firmware vector addresses and shared `idprom_init()`. Risk/study note: several PROM functions are stubbed (`prom_printf`, `prom_getbool`, `prom_getintdefault`), so callers must tolerate incomplete firmware service emulation.
