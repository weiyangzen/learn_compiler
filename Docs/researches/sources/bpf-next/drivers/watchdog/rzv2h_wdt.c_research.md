# Research: sources/bpf-next/drivers/watchdog/rzv2h_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rzv2h_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/V2H(P) and RZ/T2H, parameterized by per-SoC clock source/divider/reset-debug register capabilities.
- Key symbols/config: `struct rzv2h_of_data` drives count source, min/max clock-divider settings, timeout cycle count, and presence of separate `WDTDCR`; start programs full-window operation, restart reprograms minimum-time narrow window for rapid reset.
- Risks/study notes: restart has two branches depending on whether watchdog is already active because `WDTCR/WDTRCR` become one-shot after first refresh; timeout is effectively fixed by match-data maximum hardware heartbeat, with no custom `set_timeout` op implemented.
