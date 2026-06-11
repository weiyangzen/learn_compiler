# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_offset.h

Source group: `group-001567-d26ba910c490`
Grouped report: `Docs/researches/groups/group-001567-d26ba910c490_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_offset.h`

Purpose: register-offset definition header for AMD VCN 4.0.5 hardware blocks. It exposes numeric MMIO offsets and a paired `*_BASE_IDX` for many VCN/UVD/JPEG/UMSCH/MES sub-blocks, grouped by `addressBlock` comments and base-address annotations. This is data-only ABI/tooling material: no functions, logic, or types, just symbolic names that other driver code can use to program hardware registers without hardcoding literals.

Important symbols/configuration: the file is organized by hardware sub-blocks such as `uvd_uvddec`, `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, `uvd_lmi_adpdec`, `uvd_jpegnpdec`, `uvd_uvd_jrbc_dec`, `uvd_uvd_jmi_dec`, `uvd_uvd_jpeg_common_dec`, `uvd_uvd_jpeg_common_sclk_dec`, `uvd_uvd_pg_dec`, `uvd_vcn_umsch_dec`, `uvd_vcn_cprs64dec`, `uvd_vcn_hypdec`, and `uvd_slmi_adpdec`. Representative register families:
- Clock/power gating and reset: `regUVD_CGC_*`, `regJPEG_CGC_*`, `regUVD_SOFT_RESET*`, `regJPEG_SOFT_RESET*`, `regUVD_PGFSM_*`, `regUVD_POWER_STATUS`, `regUVD_JPEG_POWER_STATUS`.
- Command and interrupt plumbing: `regUVD_GPCOM_*`, `regUVD_*INT_*`, `regJPEG_SYS_INT_*`, `regVCN_UMSCH_SYS_INT_*`, `regVCN_MES_INTERRUPT`.
- Ring buffer control: `regUVD_RB_*`, `regUVD_OUT_RB_*`, `regUVD_AUDIO_RB_*`, `regUVD_RBC_*`, `regUVD_JRBC_*`, `regVCN_UMSCH_RB_*`.
- Memory aperture/BAR programming: many `*_64BIT_BAR_LOW/HIGH` pairs under LMI/JMI/MMSCH blocks.
- Microcontroller / scheduler / firmware-facing state: `regUVD_VCPU_*`, `regVCN_MES_*`, `regUMSCH_*`, `regVCN_UMSCH_*`.
- JPEG-specific decode/encode path control: `regUVD_JPEG_*`, `regJPEG_DEC_*`, `regJPEG_MEMCHECK_*`.
Every visible `*_BASE_IDX` is `1`, which suggests a uniform register-base selector convention for this ASIC generation.

Dependencies: this header depends only on the preprocessor and include guards. Its practical dependency is external consumers that know how to combine these offsets with the block base addresses shown in comments. It is also coupled to separately defined bitfield/mask headers; this file gives addresses only, not field layouts.

Integration role: this is a low-level interface contract between the AMD DRM driver and VCN 4.0.5 hardware. Driver init, power management, firmware messaging, ring setup, interrupt handling, and JPEG/VCN scheduling code will index registers through these macros. The addressBlock comments are useful for mapping driver subsystems to hardware regions when tracing register accesses or comparing ASIC revisions.

Risks:
- The file contains many alias names sharing the same numeric offset, especially CGC/CTRL groups like multiple `*_SUVD_CGC_GATE` or `*_SUVD_CGC_CTRL` macros all mapped to `0x00c4`/`0x00c6`; consumers must use the semantically correct alias, because the name conveys the intended block even when the address is shared.
- No type safety or namespace scoping beyond macro prefixes; collisions or accidental cross-ASIC inclusion would be hard to detect at compile time.
- Offsets are revision-specific (`vcn_4_0_5`); using this header with another VCN generation would silently target wrong registers.
- Base addresses are only comments, not machine-checked constants in this file, so tooling or humans must not treat the comments as enforced definitions.

Study notes:
- Read this as a register map, not executable code.
- Start from block boundaries and register families rather than individual macros; the volume is large, but patterns repeat.
- The most integration-relevant clusters visible here are ring-buffer registers, interrupt registers, power/reset/clock-gating registers, and memory aperture/BAR programming registers.
- MES/UMSCH sections indicate this ASIC exposes firmware-managed scheduling alongside legacy UVD/VCN controls, which is useful context when studying higher-level driver flows.
