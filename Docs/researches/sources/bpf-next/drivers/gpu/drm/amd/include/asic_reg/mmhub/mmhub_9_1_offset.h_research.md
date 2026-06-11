# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h

Source group: `group-001499-aa9a914a0360`
Grouped report: `Docs/researches/groups/group-001499-aa9a914a0360_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h`

Auto-generated-style MMHUB register offset header for AMD GPU `mmhub` 9.1 hardware. It defines symbolic MMIO register offsets and corresponding `*_BASE_IDX` values used by low-level DRM/AMDGPU code to program memory hub blocks without hardcoding numeric addresses.

- Purpose: map register names to offsets for several MMHUB sub-blocks, grouped by `addressBlock` comments and base-address comments such as `mmhub_dagbdec` (`0x68000`), `mmhub_ea_mmeadec` (`0x68400`), `mmhub_pctldec`, L1/L2 TLB blocks, ATC L2, VM shared registers, and performance counter blocks.
- Important symbols/configuration:
  - `mmDAGB0_*`: large DAGB read/write interface surface, including 32 read clients and 32 write clients (`RDCLI0..31`, `WRCLI0..31`), burst/lazy timer controls, VC controls, pending-state registers, credits, FIFO state, and perf counters.
  - `mmMMEA0_*` / `mmMMEA1_*`: memory engine arbitration and address decode programming for DRAM and IO traffic, including client-to-group maps, priority/urgency/quantum settings, address normalization, bank/hash config, chip-select decode, SDP arbitration, EDC/DSM controls, and error/perf registers.
  - `mmPCTL*`: power/control and register-engine save/restore ranges for MMHUB power-gating or deep-sleep related control.
  - `mmMC_VM_MX_L1_*`, `mmVM_L2_*`, `mmVM_CONTEXT*`, `mmVM_INVALIDATE_ENG*`: VM translation/cache control, fault handling, per-context page-table base/start/end programming, and TLB invalidation engine request/ack/range registers.
  - `mmATC_L2_*`, `mmUTCL2_*`, `mmVM_PCIE_ATS_*`, `mmVM_IOMMU_*`: address translation cache, shared virtualization, ATS, and IOMMU-facing controls.
  - Every register also has `*_BASE_IDX`, here consistently `0`, which suggests callers combine these offsets with an external base selection mechanism.
- Dependencies: this header depends only on the preprocessor and include guard. Practical dependency is on companion bitfield/mask headers and driver code that performs MMIO access; those are not shown here.
- Integration role: ABI-like hardware contract layer between ASIC-specific register layouts and the rest of the AMDGPU driver. Any code initializing MMHUB VM, configuring DRAM/IO arbitration, setting page-table apertures, handling faults, or collecting perf counters would use these constants.
- Risks:
  - This file is pure data, so semantic mistakes are offset-name mismatches rather than algorithmic bugs; a single wrong constant would misprogram hardware and be hard to diagnose.
  - Heavy duplication (`MMEA0`/`MMEA1`, many `CONTEXTn` and `INVALIDATE_ENGn` registers) increases copy/paste and maintenance risk.
  - `RESERVE*` ranges indicate undocumented or unused holes; driver code should not infer meaning from them.
  - Base-address comments are informational only; consumers must still use the correct MMIO addressing convention elsewhere.
- Study notes:
  - Read it by block, not linearly: DAGB, MMEA, PCTL, L1 TLB, VM L2, shared VM, ATC.
  - The naming scheme is useful: `CNTL`, `STATUS`, `ADDR_*`, `*_BASE_ADDR_*`, `*_START_ADDR_*`, `*_END_ADDR_*`, `PERFCOUNTER*`, and `INVALIDATE_ENG*` reveal likely programming flows.
  - The VM section is the most integration-critical: context registers plus invalidate engines define how GPU page tables are installed and flushed.
  - Because no bitfields are present here, meaningful usage requires the matching field-definition headers or call sites that assemble register values.
