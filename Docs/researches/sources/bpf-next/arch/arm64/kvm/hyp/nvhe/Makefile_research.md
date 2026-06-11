# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/Makefile

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/Makefile`
- Purpose: full nVHE build pipeline, including compilation mode, partial linking, relocation extraction, and final symbol prefixing.
- Important symbols/config:
  defines `__KVM_NVHE_HYPERVISOR__`, disables exports/MMIO tracing, removes stack protector/ftrace/SCS/unwind/profile flags, builds `.nvhe.o` objects, generates `hyp.lds`, `hyp-reloc.S`, `kvm_nvhe.o`.
  `hyp-obj-y` lists the nVHE object composition.
- Dependencies/integration:
  the six-step pipeline converts standard objects into a self-contained `.hyp.*` linked payload with runtime-relocation metadata and `__kvm_nvhe_` symbol prefixing.
- Risks:
  relocation-generation tooling (`gen-hyprel`) and linker-script conventions are essential; breakage here is build-time but catastrophic.
  comments note LLVM profile sections can break relocation processing, hence explicit flag filtering.
- Study notes:
  this Makefile explains the nVHE binary model better than code comments elsewhere.
