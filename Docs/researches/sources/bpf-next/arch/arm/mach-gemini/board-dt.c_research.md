# Research: sources/bpf-next/arch/arm/mach-gemini/board-dt.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-gemini/board-dt.c`
- Purpose: DT machine descriptor for Gemini, plus an idle workaround and optional early UART mapping for debug.
- Important symbols: `gemini_idle()`, `gemini_init_machine()`, optional `gemini_map_io()`, `gemini_board_compat`.
- Dependencies/integration/risk: `gemini_idle()` explicitly enables IRQs around `cpu_do_idle()` due to broken hardware and calls out race risk in comments; this is the main notable behavior.
