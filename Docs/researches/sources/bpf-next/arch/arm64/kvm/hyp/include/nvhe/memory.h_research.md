# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/memory.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/memory.h`
- Purpose: foundational pKVM memory metadata and state encoding for host/hyp/guest page ownership.
- Important symbols/config:
  `enum pkvm_page_state`, SW-bit encoders `pkvm_mkstate()`/`pkvm_getstate()`, `struct hyp_page`, vmemmap helpers, host/hyp state accessors, refcount helpers.
- Dependencies/integration:
  used by allocators, mem-protect code, and hyp stage-1/stage-2 ownership machinery.
- Risks:
  state uses compressed bit encodings and complemented storage for hyp state; subtle but important for zero-initialized boot assumptions.
  comments mention “meta-states” not always directly encoded in guest PTE bits.
- Study notes:
  this file is the conceptual model for pKVM page ownership.
