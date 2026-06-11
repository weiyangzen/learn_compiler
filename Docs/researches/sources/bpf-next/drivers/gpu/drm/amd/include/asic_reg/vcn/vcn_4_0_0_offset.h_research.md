# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_offset.h

Source group: `group-001565-164c31b3684c`
Grouped report: `Docs/researches/groups/group-001565-164c31b3684c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_offset.h`

Purpose: register-offset definition header for AMD VCN 4.0.0 hardware blocks. It is pure data: `#define` macros map symbolic register names to MMIO offsets plus companion `*_BASE_IDX` values, grouped by hardware address block comments such as `uvd0_uvddec`, `uvd0_ecpudec`, `uvd0_uvd_rbcdec`, `uvd0_lmi_adpdec`, JPEG blocks, power-gating (`uvd0_uvd_pg_dec`), MMSCH, and indirect index spaces (`uvdctxind`, `lmi_adp_indirect`).

Important symbols/configuration: the file exposes the control surface for most VCN sub-engines. Examples visible here include clock/power-gating controls (`regUVD_CGC_*`, `regJPEG_CGC_*`, `regUVD_PGFSM_*`), firmware and interrupt mailboxes (`regUVD_GPCOM_*`, `regUVD_DRV_FW_MSG`, `regUVD_FW_DRV_MSG_ACK`, `regMMSCH_*MAILBOX*`), ring buffer setup (`regUVD_RB_BASE_*`, `regUVD_RB_SIZE*`, `regUVD_RB_RPTR/WPTR*`, `regUVD_JRBC_*`), memory aperture/BAR programming (`regUVD_LMI_*_64BIT_BAR_*`, `regUVD_JMI_*_64BIT_BAR_*`), JPEG decode control (`regUVD_JPEG_*`), RAS/status registers (`regVCN_RAS_CNTL`, `regUVD_RAS_*`), and MES/UMSCH scheduling/debug registers (`regVCN_UMSCH_*`, `regVCN_MES_*`). `ix*` macros at the end define indirect-register indices rather than direct MMIO offsets.

Dependencies and integration role: this header is meant to be included by AMDGPU/DRM driver code that performs low-level register reads/writes. The dependency is symbolic rather than functional: driver logic elsewhere will combine these offsets with block base addresses from the comments and use the names as the ABI between software and fixed hardware register layout. The `*_BASE_IDX` constants imply support code distinguishes register spaces or BAR/indexed access methods.

Risks: correctness is entirely in the numeric mapping. A wrong offset, wrong block selection, or misuse of direct `reg*` versus indirect `ix*` constants would program the wrong hardware register. Several aliases intentionally share the same numeric offset, especially CGC gate/control registers for different subunits, so readers must not assume distinct names imply distinct addresses. The header also mixes legacy UVD naming with newer VCN/MES/JPEG naming, which increases the chance of using the wrong family during bring-up or debug.

Study notes: read this as a hardware map, not executable logic. Start from block comments and scan by subsystem: decode core, VCPU/cache, MPC, RBC, LMI, JPEG, power-gating, MMSCH, then MES/UMSCH. The repeated patterns are useful: most engines expose base/size/rptr/wptr rings, interrupt enable/status/ack triplets, and paired low/high 64-bit BAR registers. The later MES/UMSCH region is especially scheduler/firmware-oriented and appears newer than the classic UVD blocks.
