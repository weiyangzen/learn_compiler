# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_0_0_offset.h

Source group: `group-001524-86531588720b`
Grouped report: `Docs/researches/groups/group-001524-86531588720b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_0_0_offset.h`

- Purpose: register offset map for the `osssys_osssysdec` block at base address `0x4280`. It is pure preprocessor data: symbolic register names to per-block offsets plus `*_BASE_IDX` constants.
- Important symbols/configuration: the file clusters the interrupt handler (`IH`) register space into visible functional groups:
  - VMID/PASID lookup tables: `regIH_VMID_[0..15]_LUT`, `regIH_VMID_[0..15]_LUT_MM`
  - interrupt cookies/metadata: `regIH_COOKIE_[0..7]`
  - ring buffer control: `regIH_RB_*`, `regIH_RB_*_RING1`, doorbells, writeback addresses
  - global IH control/status: `regIH_CNTL`, `regIH_CLK_CTRL`, `regIH_STATUS`, `regIH_PERFMON_CNTL`
  - virtualization / VF observability: `regIH_VF_RB_STATUS*`, `regIH_ACTIVE_FCN_ID`, `regIH_VIRT_RESET_REQ`
  - filtering/remap/security paths: `regIH_CLIENT_CFG*`, `regIH_CID_REMAP_*`, `regIH_INT_DROP_*`, `regIH_GPU_IOV_VIOLATION_LOG*`
  - mailbox/semaphore: `regSEM_MAILBOX`, `regSEM_MAILBOX_CLEAR`
- Dependencies: intended to be consumed with matching bitfield-mask headers such as the visible `osssys_7_0_0_sh_mask.h`; by itself it gives addresses only, not field layouts. Runtime users would add these offsets to the block base and use MMIO helpers elsewhere.
- Integration role: this is ABI-relevant hardware description data for ASIC-specific driver code. The many `LAST_PART*` macros look like register-space sentinels or partition markers rather than feature registers.
- Risks: no type safety, no semantic checks, and many near-identical names make wrong-register usage easy. Mixing this header with another ASIC revision would silently retarget MMIO. `*_BASE_IDX` is uniformly `0` here, so any caller expecting multiple index spaces must supply that logic externally.
- Study notes: start with the ring-buffer path (`RB_CNTL/RPTR/WPTR/BASE`) and the fault/virtualization diagnostics (`VF_RB_STATUS*`, `GPU_IOV_VIOLATION_LOG*`), because those expose the operational model of interrupt ingestion and VF isolation most clearly.
