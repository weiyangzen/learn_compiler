# Research: sources/bpf-next/arch/mips/loongson2ef/Kconfig

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/Kconfig`
Purpose: Kconfig for Loongson2EF machines and CS5536 options.

Important symbols/configuration: machine choice between `LEMOTE_FULOONG2E` and `LEMOTE_MACH2F`; both select large bundles of Loongson-specific arch capabilities; optional `CS5536_MFGPT` timer depends on `CS5536 && !HIGH_RES_TIMERS`; helper bools `CS5536`, `LOONGSON_UART_BASE`, `LOONGSON_MC146818`.

Dependencies/integration: drives compilation of `common/`, board dirs, and whether CS5536 timer virtualization is used instead of generic R4K timer paths.

Risks: `CS5536_MFGPT` explicitly conflicts with high-resolution timers and is required for correct CPUFreq timing on these systems per help text.

Study notes: this is the policy switchboard for the Loongson subset here.
