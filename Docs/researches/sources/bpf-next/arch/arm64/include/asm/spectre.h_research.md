# Research: sources/bpf-next/arch/arm64/include/asm/spectre.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/spectre.h`
Purpose: arch interface for Spectre/Meltdown mitigations. It defines mitigation-state enums, hypervisor-vector selection, per-CPU `bp_hardening_data`, inline branch-predictor hardening dispatch, and a large set of mitigation query/patch prototypes. Risk: enum order is coupled to `__bp_harden_hyp_vecs`, and alternative-capability gating means behavior can change after boot-time feature finalization.
