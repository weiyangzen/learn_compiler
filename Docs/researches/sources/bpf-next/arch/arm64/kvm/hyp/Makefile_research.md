# Research: sources/bpf-next/arch/arm64/kvm/hyp/Makefile

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/Makefile`
- Purpose: top-level build glue for shared hyp code.
- Important symbols/config:
  adds `vhe/`, `nvhe/`, and `pgtable.o` under `CONFIG_KVM`; injects `include/` into assembler and C flags.
- Dependencies/integration:
  shared hyp code is split between VHE and nVHE subtrees; this Makefile ensures common headers are visible.
- Risks:
  minimal, but include-path coupling means header layout is part of build contract.
- Study notes:
  useful as the build entry point before diving into the larger `hyp/nvhe/Makefile`.
