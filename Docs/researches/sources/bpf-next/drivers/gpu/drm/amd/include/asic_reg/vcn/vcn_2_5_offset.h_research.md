# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h

Source group: `group-001562-a4212a5b48e6`
Grouped report: `Docs/researches/groups/group-001562-a4212a5b48e6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h`

Purpose: generated-style register-offset header for AMD VCN/UVD/JPEG hardware blocks. It defines symbolic MMIO offsets and `*_BASE_IDX` selectors for VCN 2.5, with a few explicitly labeled VCN/JPEG 2.6 additions at the end. This is data-only ABI/support code for low-level driver register access, not executable logic.

Important symbols/configuration:
- Register names are grouped by hardware address block comments plus base addresses, such as `uvd0_mmsch_dec` (`0x1e000`), `uvd0_jpegnpdec` (`0x1e200`), `uvd0_uvd_jmi_dec`, `uvd0_uvd_pg_dec`, `uvd0_uvddec`, `uvd0_uvd_rbcdec`, and `uvd0_lmi_adpdec`.
- Each register has a numeric offset macro and a companion `*_BASE_IDX` macro. Most JPEG/JMI/JRBC blocks use `BASE_IDX 0`; later UVD/PG/LMI blocks mostly use `BASE_IDX 1`. Consumers likely combine both with an indexed register-access macro.
- Functional clusters visible in naming:
  - MMSCH virtualization/context setup: `mmMMSCH_VF_*`.
  - JPEG decode/encode control, ring buffers, tiling, interrupts, resets: `mmUVD_JPEG_*`, `mmJPEG_DEC_*`, `mmJPEG_ENC_*`.
  - JRBC/RBC ring and indirect buffer control: `mmUVD_JRBC_*`, `mmUVD_RBC_*`.
  - JMI/LMI memory interface and VMID/BAR programming: many `*_64BIT_BAR_*`, `*_VMID`, `*_CTRL`.
  - Power-gating / clock-gating / perf counters: `mmUVD_PGFSM_*`, `mmJPEG_CGC_*`, `mmUVD_CGC_*`, `*_PERFMON_*`.
  - Core UVD command/ring/context registers: `mmUVD_STATUS`, `mmUVD_SOFT_RESET*`, `mmUVD_RB_*`, `mmUVD_CTX_*`, `mmUVD_GPCOM_*`.
  - RAS additions noted as “VCN 2_6_0 regs” and “JPEG 2_6_0 regs”: `mmUVD_RAS_*`, `mmVCN_RAS_CNTL`.

Dependencies:
- Depends on surrounding DRM AMD driver code to supply register read/write helpers and ASIC-version-specific inclusion.
- The semantic meaning of fields is not here; bit definitions must live in separate mask/shift headers or implementation code.
- Address-block comments are part of the dependency story: users must know which HW sub-block/base window each offset belongs to.

Integration role:
- Serves as the canonical offset map for VCN 2.5-era multimedia hardware programming in the AMDGPU/DRM stack.
- Enables firmware loading, command submission, ring management, memory aperture setup, interrupt handling, reset sequencing, power management, and JPEG encode/decode control by giving stable symbolic names instead of raw offsets.
- The final 2.6-labeled macros suggest this header may cover a compatibility span broader than the filename alone.

Risks:
- Header name says `vcn_2_5`, but trailing comments/macros include 2.6-only RAS/JPEG registers; version mixing can cause accidental use on unsupported ASICs if callers do not gate by IP version.
- This file exposes only offsets, not validity constraints; writing the wrong register for the wrong block/base index or power state would be a runtime hardware fault risk.
- Large macro surface with near-duplicate names (`JPEG` vs `ENC_JPEG`, `JRBC` vs `EJRBC`, multiple ring instances) makes copy/paste mistakes plausible.
- `BASE_IDX` differences are subtle but important; treating all registers as belonging to one index space would misaddress hardware.

Study notes:
- Read this as a hardware map, not as API logic. The most useful structure is by address-block comment.
- Track recurring control patterns across blocks: `INT_EN/STATUS/ACK`, `SOFT_RESET`, `RB_BASE/RPTR/WPTR/SIZE`, `*_64BIT_BAR_*`, `*_VMID`.
- For later source reading, this header pairs naturally with code that programs UVD/VCN rings, JPEG engines, LMI/JMI apertures, and power-gating flows.
