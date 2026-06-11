## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

Partial view of a generated AMDGPU NBIO 7.4 register bitfield header. This chunk defines C preprocessor macros for register field shifts and masks, organized by commented `addressBlock` groups. It contains no functions, structs, includes, or executable logic in the visible range.

Purpose: provide symbolic `_SHIFT` and `_MASK` constants used by AMD DRM driver code to compose, extract, and update NBIO/BIF/SYSHUB/GDC/SION hardware register fields without hard-coding bit positions.

Important visible symbol groups:
- PCIe capability/config fields for SR-IOV virtual functions, including ATS and ARI capability/control fields.
- Indirect MMIO access registers: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `SYSHUB_INDEX`, `PCIE_INDEX`, `PCIE_DATA`.
- Scratch registers: `SBIOS_SCRATCH_*`, `BIOS_SCRATCH_*`, `BIF_SCRATCH*`, `SYSHUB_SCRATCH_*`.
- Interrupt/error controls: `BIF_RLC_INTR_CNTL`, `BIF_VCE_INTR_CNTL`, `BIF_UVD_INTR_CNTL`, `EP_PCIE_INT_CNTL`, `EP_PCIE_INT_STATUS`, `BIF_DOORBELL_INT_CNTL`, mailbox interrupt bits, RAS status/control fields.
- PCIe endpoint/downstream controls: `EP_PCIE_*`, `DN_PCIE_*`, `PCIE_*`, link speed straps, AER/error-reporting knobs, LTR, DPA, requester ID, RX/TX behavior.
- RCC/BIF virtualization and aperture controls: SR-IOV invalid access logging, doorbell aperture enable, XDMA bounds, peer framebuffer offsets, bus number capture/listing, GPUIOV config sizes.
- Doorbell and HDP flush machinery: doorbell ranges for SDMA/IH/MMSCH/ACV, fence enable bits, self-ring GPA aperture, `GPU_HDP_FLUSH_REQ/DONE`.
- Power/reset/clock controls: BACO control and timers, MGCG/deepsleep controls, hard/soft reset controls, PF/VF FLR reset bits.
- NIC400 and SION QoS/credit fields: outstanding transaction limits, rate/flow-control settings, read/write response/request burst targets and timeslots.

Dependencies and integration: visible code depends only on the C preprocessor. It is intended to be included by AMDGPU NBIO implementation code alongside matching register-address definitions, though those are not visible in this chunk. The macro naming convention encodes `REGISTER__FIELD_{SHIFT,MASK}`, enabling common register helper patterns such as mask/shift field updates.

Risks:
- This is hardware ABI data: incorrect masks or shifts can silently misprogram PCIe, power, reset, virtualization, interrupt, or RAS behavior.
- The chunk starts mid-definition and ends truncated at `GDCSOC_RAS_LEAF4_`, so include guards, provenance comments, and complete final macros are not visible.
- Many similarly named blocks repeat with prefixes like `EP_`, `DN_`, `GDC0_`, `SYSHUB_*_SOCCLK`, and `*_SHUBCLK`; using the wrong prefix can target a different functional block.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require care in typed arithmetic and logging, especially when combined with signed types.

Study notes: treat this file as a register map, not hand-written logic. Read by address block first, then by register family. For driver changes, verify the target ASIC block and register instance before reusing a macro with a similar name. Use masks together with their matching shifts; do not assume fields with the same name have identical placement across prefixed register variants.
