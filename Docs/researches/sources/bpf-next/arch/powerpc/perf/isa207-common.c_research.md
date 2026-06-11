# Research: sources/bpf-next/arch/powerpc/perf/isa207-common.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/isa207-common.c`
- Purpose: common constraint solving, MMCR programming, and sampled-memory metadata decoding for ISA 2.07+ PMUs (POWER8/9/10 lineage).
- Important symbols/config: exported helpers `isa207_get_constraint()`, `isa207_compute_mmcr()`, `isa207_get_alternatives()`, `isa207_get_mem_data_src()`, `isa207_get_mem_weight()`, and `isa3XX_check_attr_config()`.
- Dependencies: heavily uses macros from `isa207-common.h`, CPU feature checks, MMCR/MMCRA/SIER SPR access, and perf memory sample encodings.
- Integration role: backend logic shared by chip-specific PMUs such as POWER10; converts raw perf attr event encodings into schedulable PMC/MMCR assignments and sample annotations.
- Risks: architecture-version branching is dense and subtle, especially for threshold encoding, SDAR mode, and memory-source decoding; mistakes here would misprogram hardware globally across multiple PMUs.
- Study notes: the two main themes are constraint synthesis for group scheduling and MMCR register construction from raw event fields.
