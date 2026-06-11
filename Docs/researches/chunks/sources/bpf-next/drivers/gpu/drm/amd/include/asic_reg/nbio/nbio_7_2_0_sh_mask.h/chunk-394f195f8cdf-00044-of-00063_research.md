## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register field header. It defines preprocessor constants for bit shifts and masks used to read, compose, and modify hardware register fields for NBIO 7.2.0 blocks. There is no executable logic here; the file is ABI/hardware-interface relevant because these constants encode register layout.

Important symbol groups visible:

- `PARITY_ERROR_STATUS_UCP_GRP3` through `GRP7`: one bit per `ParityErrDetected_Id0..31`, with shifts `0x0..0x1f` and masks covering the full 32-bit register.
- `PARITY_COUNTER_UCP_GRP0..7`: `ThresholdCounter` in bits `0..15`, `ResetEn` at bit `31`.
- RAS/error handling controls:
  - `MISC_SEVERITY_CONTROL`
  - `MISC_RAS_CONTROL`
  - `ErrEvent_ACTION_CONTROL`
  - `ParitySerr_ACTION_CONTROL`
  - `ParityFatal_ACTION_CONTROL`
  - `ParityNonFatal_ACTION_CONTROL`
  - `ParityCorr_ACTION_CONTROL`
  - many `PCIE0Port[A-G]*_ACTION_CONTROL` and `NBIF1Port[A-C]*_ACTION_CONTROL` registers
- Sync, NMI, poison, and APML status/control:
  - `SYNCFLOOD_STATUS`
  - `NMI_STATUS`
  - `POISON_ACTION_CONTROL`
  - `EGRESS_POISON_STATUS_LO/HI`
  - `EGRESS_POISON_MASK_LO/HI`
  - `EGRESS_POISON_SEVERITY_DOWN/UPPER`
  - `APML_STATUS`, `APML_CONTROL`, `APML_TRIGGER`
- Address block markers divide register domains:
  - `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`
  - `nbio_nbif0_bif_bx_SYSDEC`
  - `nbio_nbif0_syshub_mmreg_syshubdec`
  - `nbio_nbif0_rcc_strap_BIFDEC1`
  - `nbio_nbif0_rcc_ep_dev0_BIFDEC1`
- BIF/MMIO access registers:
  - `BIF_BX_PF2_MM_INDEX`, `BIF_BX_PF2_MM_DATA`, `BIF_BX_PF2_MM_INDEX_HI`
  - `BIF_BX2_PCIE_INDEX/DATA` and `INDEX2/DATA2`
  - BIOS/SBIOS scratch registers
  - interrupt controls for RLC, VCE, UVD
  - GFX MMIO CAM address/remap/control/completion registers
- Strap configuration fields dominate the later part of the chunk:
  - `RCC_STRAP3_RCC_BIF_STRAP0..5`
  - `RCC_STRAP3_RCC_DEV0_PORT_STRAP0..9`
  - `RCC_STRAP3_RCC_DEV0_EPF0_STRAP*`
  - `RCC_STRAP3_RCC_DEV0_EPF1_STRAP*`
  These encode PCIe capability, SR-IOV, PASID, ATS, ACS, AER, MSI/MSI-X, BAR aperture, power management, link speed, lane equalization, device/vendor IDs, subsystem IDs, class codes, and endpoint function enables.

Dependencies are purely preprocessor-based. Consumers are expected to include this header alongside corresponding address/register definition headers and use these `*_SHIFT` and `*_MASK` constants with MMIO/SMN/PCIe register access helpers elsewhere in the AMD DRM driver. This chunk itself declares no types, functions, includes, or conditional compilation.

Integration role: it provides the field-level contract between AMDGPU driver code and NBIO hardware registers. Driver code can extract fields with `(value & FIELD_MASK) >> FIELD_SHIFT` or write fields by shifting into the masked position. The repeated action-control layouts suggest shared programming patterns for different error classes and PCIe/NBIF ports, but this chunk only exposes the raw constants.

Risks and cautions:

- The constants are hardware-contract data. A wrong mask or shift can silently program the wrong register bits, causing PCIe, RAS, interrupt, SR-IOV, BAR, or power-management misbehavior.
- Many fields are single-bit enables/disables with inverted-sounding names such as `*_DIS`, `*_IGNORE_*`, and `*_OutputDis`; callers must preserve semantic polarity.
- Some masks use compact literals like `0xFFL`, `0x001FL`, and full-width `0xFFFFFFFFL`; code should use suitable unsigned register-width types to avoid sign/width surprises.
- The chunk starts and ends mid-file, so surrounding include guards, register addresses, adjacent field definitions, and naming conventions are not visible here.
- Several empty comment-only register headings appear, such as `RCC_STRAP3_RCC_BIF_STRAP6` and some EPF strap entries, indicating either reserved/unimplemented registers or definitions located outside this visible slice.

Study notes:

- Treat this as machine-generated register metadata, not hand-written business logic.
- Learn the naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- For RAS study, follow the path from parity status bits, counters, severity controls, action controls, sync flood/NMI status, poison status, and APML control.
- For PCIe/SR-IOV study, focus on the `RCC_STRAP3_*` fields, especially endpoint function straps, BAR aperture sizing, PASID/ATS/ACS/AER, MSI/MSI-X, and VF mapping fields.
