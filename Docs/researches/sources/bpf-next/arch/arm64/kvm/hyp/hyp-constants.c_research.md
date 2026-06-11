# Research: sources/bpf-next/arch/arm64/kvm/hyp/hyp-constants.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/hyp-constants.c`
- Purpose: build-time constant emitter for hyp/pKVM structure sizes.
- Important symbols/config:
  `DEFINE(STRUCT_HYP_PAGE_SIZE, ...)`, `DEFINE(PKVM_HYP_VM_SIZE, ...)`, `DEFINE(PKVM_HYP_VCPU_SIZE, ...)`.
- Dependencies/integration:
  consumed by kbuild-generated headers/assembly needing exact C struct sizes.
- Risks:
  size changes propagate into assembly/build contracts; this file is the explicit synchronization point.
- Study notes:
  pure kbuild helper; no runtime behavior.
