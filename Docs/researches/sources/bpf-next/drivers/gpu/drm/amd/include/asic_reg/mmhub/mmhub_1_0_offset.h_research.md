# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h

Source group: `group-001488-f83531ea5d40`
Grouped report: `Docs/researches/groups/group-001488-f83531ea5d40_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h`

Purpose: this header is a pure register map for MMHUB 1.0 hardware. It defines numeric MMIO offsets and companion `*_BASE_IDX` macros for multiple MMHUB sub-blocks, letting driver code address MMHUB, VM, ATC, power-control, and memory-arbitration registers without hardcoding literals.

Important symbols/configuration:
- `mmDAGB0_*` / `mmDAGB1_*`: DAGB read/write client, credit, VC, pending-state, FIFO, and perf counter registers. The `0` and `1` instances mirror each other with shifted offsets.
- `mmMMEA0_*` / `mmMMEA1_*`: DRAM/IO arbitration, client-to-group mapping, priority/urgency tuning, address normalization/decoding, SDP credits, ECC/EDC, DSM, and perf counters.
- `mmPCTL*`: MMHUB power/deepsleep and register-engine save/restore control.
- `mmMC_VM_MX_L1_*`, `mmATC_L2_*`, `mmVM_L2_*`, `mmVM_CONTEXT*`, `mmVM_INVALIDATE_ENG*`: VM L1/L2 TLB status, perf counters, context enable/page-table windows, invalidate engines, protection-fault control, and cache controls.
- Shared/virtualization-related registers include `mmMC_VM_FB_SIZE_OFFSET_VF*`, `mmVM_PCIE_ATS_CNTL_VF_*`, `mmVM_IOMMU_*`, `mmMC_VM_MARC_*`, and framebuffer/aperture registers.
- A few plain bit-position macros appear alongside register offsets: `VMC_TAP_PDE_REQUEST_SNOOP_OFFSET`, `VMC_TAP_PTE_REQUEST_SNOOP_OFFSET`, `CONTEXT0_CNTL_ENABLE_OFFSET`, `CONTEXT0_CNTL_PAGE_TABLE_DEPTH_OFFSET`.

Dependencies:
- No code, types, or structs; only preprocessor constants behind `_mmhub_1_0_OFFSET_HEADER`.
- Intended to be paired with register field-mask/shift headers and low-level register read/write helpers elsewhere in the AMDGPU stack.
- The file’s comments expose per-block base addresses (`0x68000`, `0x68400`, etc.), but those are comments only; callers must combine the defined offsets with the correct access path externally.

Integration role:
- This is ABI-adjacent hardware-description data. MMHUB init, VM setup, TLB invalidation, fault handling, ATS/IOMMU configuration, power management, and performance instrumentation code depend on these exact numeric mappings.
- The repeated instance layout (`DAGB0/1`, `MMEA0/1`, many `VM_CONTEXTn`, many invalidate engines) suggests higher-level code can iterate programmatically over instances once it knows the stride pattern.

Risks:
- Very high correctness sensitivity: a wrong offset writes the wrong register.
- No type safety or semantic grouping beyond naming; read/write, DRAM/IO, and context/engine instance confusion is easy.
- Variant aliasing is present at the bottom: `mmMMEA0_EDC_CNT_VG20`/`mmMMEA0_EDC_CNT2_VG20` and the `MMEA1` equivalents reuse offsets already assigned to other `DSM_*` names, so consumers must know which ASIC naming convention applies.
- `*_BASE_IDX` is uniformly `0` in this excerpt, which can mislead maintainers into assuming indexing is irrelevant everywhere.

Study notes:
- Read the file by address block, not linearly: `dagbdec`, `mmeadec`, `pctldec`, `l1tlb`, `utcl2`, `vmshared*`.
- The most operationally important families are the VM context registers, invalidate-engine triplets (`SEM`/`REQ`/`ACK` plus address ranges), and protection-fault registers.
- The comments’ base addresses are part of the mental model even though they are not compiled into macros.
- The naming scheme is consistent enough that gaps or aliases usually signal hardware variant support rather than accidental duplication.
