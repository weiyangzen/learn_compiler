# Research: sources/bpf-next/arch/mips/sibyte/Kconfig

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/Kconfig`
- Purpose: configuration matrix for SiByte SB1/BCM112x/BCM1480-class SoCs, console choice, bus watcher, profiling, and stepping-specific CPU feature selection.
- Key symbols/configuration: SoC family bools (`SIBYTE_SB1250`, `SIBYTE_BCM1x80`, etc.), stepping choice (`CPU_SB1_PASS_*`), `SIBYTE_CFE_CONSOLE`, `SIBYTE_BUS_WATCHER`, `SIBYTE_BW_TRACE`, `SIBYTE_TBPROF`.
- Dependencies/integration: selects timer/clocksource, firmware, IRQ, SMP, and profiling capabilities consumed by the platform code.
- Risks/study notes: stepping selection materially changes enabled CPU features (`CPU_HAS_PREFETCH`, pass-2 handling), so it is not cosmetic.
