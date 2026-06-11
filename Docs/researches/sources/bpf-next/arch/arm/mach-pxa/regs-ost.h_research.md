# Research: sources/bpf-next/arch/arm/mach-pxa/regs-ost.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/regs-ost.h`
Purpose: OS timer/watchdog register definitions. Key symbols/config: `OST_PHYS`, `OST_LEN`, match registers `OSMR*`, counter `OSCR`, status `OSSR`, watchdog enable `OWER`, interrupt enable `OIER`, and related bit masks. Dependencies/integration: used by timer init and `reset.c` watchdog-triggered hard reset path. Risks/study notes: these are raw MMIO aliases via `io_p2v()`, so correct mapping from `generic.c` is assumed.
