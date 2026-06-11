# Research: sources/bpf-next/arch/riscv/lib/strcmp.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/strcmp.S`
- Purpose and integration: `strcmp` with baseline bytewise path plus an alternatives-selected ZBB optimized implementation.
- Key symbols/config/deps/risks: `__ALTERNATIVE_CFG` patches in `strcmp_zbb` only when config and hardware/toolchain support align. Study the aligned-word ZBB loop: it uses `orc.b` null detection and branchless sign synthesis rather than returning raw byte differences.
