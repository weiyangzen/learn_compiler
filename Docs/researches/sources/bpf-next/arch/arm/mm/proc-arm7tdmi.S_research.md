# Research: sources/bpf-next/arch/arm/mm/proc-arm7tdmi.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm7tdmi.S`
- Purpose: Minimal noMMU backend for ARM7TDMI-class cores and several SoC-specific IDs.
- Key symbols/config: All operational functions are no-ops or direct returns; `arm7tdmi_proc_info` macro emits records for multiple vendors/SoCs with optional extra HWCAPs.
- Dependencies/integration: Uses `nommu_early_abort`-style table shape via `define_processor_functions(... nommu=1)` and generic `v4_cache_fns`.
- Risks/study notes: Almost all behavior is delegated to higher-level noMMU code; the important content is CPU identification metadata, not runtime logic.
