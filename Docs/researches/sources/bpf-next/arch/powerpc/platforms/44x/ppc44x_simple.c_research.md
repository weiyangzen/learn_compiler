# Research: sources/bpf-next/arch/powerpc/platforms/44x/ppc44x_simple.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/ppc44x_simple.c`
Purpose: minimal machine definition for generic PowerPC 44x boards whose board differences are expected to be handled by DT and device drivers, not custom board files. Important symbols: `ppc44x_of_bus[]` controls which OF buses are populated; `ppc44x_probe()` matches against the static `board[]` compatibility list and forces `PCI_REASSIGN_ALL_RSRC`; `define_machine(ppc44x_simple)` wires IRQ, restart, and progress hooks. Dependencies are DT helpers (`of_machine_is_compatible`, `of_platform_bus_probe`) plus 4xx UIC/PPCI helpers. Integration role is early machine selection plus later platform device population. Risk/study note: compatibility is intentionally broad, so wrong DT compatibility strings or boards needing extra quirks must use a dedicated board file instead of extending this list casually.
