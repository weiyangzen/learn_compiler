# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_mmu_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_mmu_masks.h`
Bitfield definitions for `DCORE0_HMMU0_MMU` (`MMU`). Purpose is full MMU control: enable/bypass, ordering features, trace and link-list options, VA ordering masks, DDR sizing/scrambling, page/access error capture, interrupt masking/clearing, pipeline credits, static multi-page sizes, slice/core cache-credit controls, page-fault/access IDs, secure/private DDR range registers, illegal-address capture, RAZWI tracking, source-number override, and RAZWI address capture. Important symbols include `FEATURE_ENABLE_*`, `ACCESS_PAGE_ERROR_VALID_*`, `PIPE_CREDIT_*`, `STATIC_MULTI_PAGE_SIZE_*`, and the many security-range registers. Dependency is on the matching regs header. Integration role is the programming model for a Gaudi2 HMMU instance and its fault/security behavior. Risks are high: this is security- and correctness-critical state, with many fields affecting translation semantics and legal address windows.
