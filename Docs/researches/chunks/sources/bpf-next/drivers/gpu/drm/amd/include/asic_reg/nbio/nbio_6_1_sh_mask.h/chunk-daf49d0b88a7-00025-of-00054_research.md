## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It contains C preprocessor `#define`s for register field shifts and masks, mostly for `DWC_E12MP_PHY_X4_NS_X4_0_*` PHY/PCS/FSM/AON registers. The visible region is data-only metadata: no functions, structs, includes, or executable logic appear in this chunk.

Important symbol patterns:

- `...__FIELD__SHIFT` gives the bit offset for a field.
- `...__FIELD_MASK` gives the bit mask, generally with `L` integer suffix.
- Large repeated memory-bank definitions such as `RAWCMNX_DIG_MEM_CMN4_B0_R14` through `CMN6_B6_R31` expose a single `DATA` field at shift `0x0` with mask `0xFFFFL`, indicating 16-bit register payloads.
- Control/override registers define real subfields, for example:
  - `RAWCMNX_DIG_CMN_CTL`: `PHY_FUNC_RST`.
  - `RAWCMNX_DIG_MPLLA_*` / `MPLLB_*`: bandwidth and SSC override fields.
  - `RAWLANEX_DIG_PCS_XF_TX_*` and `RX_*`: PCS request/reset/rate/width/pstate/lane adaptation controls and status.
  - `RAWLANEX_DIG_FSM_*`: FSM override, monitor, fast calibration/adaptation flags, and common calibration status.
  - `RAWLANEX_DIG_AON_*`: AFE/DFE offset, phase adjust, and MPLL coarse tune fields.

Dependencies are implicit: downstream AMDGPU C code likely combines these masks/shifts with matching register-offset headers and MMIO/register helper macros. This file itself depends only on the C preprocessor and does not show type definitions or helper APIs in the provided chunk.

Integration role: this header is part of the ASIC register-description layer for AMD NBIO 6.1. It lets driver code manipulate hardware register fields symbolically instead of hard-coding bit positions. The naming suggests a PCIe/PHY lane block with common PLL, PCS TX/RX, FSM calibration, and analog always-on tuning controls.

Risks and caveats:

- The chunk starts mid-line and ends mid-token, so file guards, includes, surrounding register families, and final completeness are not visible.
- These constants must match hardware documentation exactly; a wrong mask/shift can silently corrupt PHY, PLL, lane training, or calibration behavior.
- Many registers include reserved masks. Driver code should avoid writing reserved bits except through documented read-modify-write sequences.
- The repetition is high and likely generated; manual edits would be error-prone and should be avoided unless regenerated from the authoritative register source.

Study notes: read this as an ABI-like hardware contract rather than normal application code. The useful workflow is to pair a register name from driver code with its `__SHIFT`/`_MASK` definitions here, then verify how the value is packed, masked, and written by the surrounding AMDGPU register-access macros.
