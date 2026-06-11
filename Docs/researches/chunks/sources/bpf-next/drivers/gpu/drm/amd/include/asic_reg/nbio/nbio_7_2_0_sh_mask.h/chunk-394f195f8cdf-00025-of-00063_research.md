## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO/PCIe register bitfield header. It defines preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No functions, structs, includes, or executable logic are visible.

Important visible areas:
- Continuation of `BIF_CFG_DEV0_EPF4_0_*` PCIe endpoint-function register masks, including Device Control 2, Link Cap/Control/Status 2, MSI/MSI-X, vendor-specific extended capability, AER error status/mask/severity, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and TPH requester/st-table fields.
- Full start of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, defining `BIF_CFG_DEV0_EPF5_0_*` fields for PCI config header registers, power management, PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, ARI, and TPH tables.
- Start of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, repeating the same PCI config/header capability pattern before the chunk cuts off inside `BIF_CFG_DEV0_EPF6_0_DEVICE_CN...`.

Dependencies and integration role:
- This header provides symbolic constants for bit extraction, masking, and register programming elsewhere in AMD DRM code.
- The visible definitions are ABI/hardware-layout-sensitive: register fields such as PCI command/status, PCIe link state, MSI/MSI-X control, AER status, ACS/PASID/ARI controls, and TPH table entries must match the GPU ASIC’s hardware register specification.
- Address block comments identify endpoint-function blocks but actual register addresses are not visible in this chunk.

Risks:
- Manual edits are high risk because masks and shifts encode hardware bit layouts.
- Many blocks are near-duplicates across `EPF4`, `EPF5`, and `EPF6`; copy/paste or scripted regeneration errors could silently affect only one endpoint function.
- Some macro names intentionally look awkward because the field name already includes `MASK`, producing names like `...UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`.
- The visible typo-like spelling `TPH_REQR_EXTND_TPH_REQR_SUPPORED` appears in macro names; consumers must use the exact generated symbol.
- The chunk begins and ends mid-file, so surrounding include guards, address definitions, and remaining `EPF6` fields are not visible.

Study notes:
- Read these macros as register documentation: `SHIFT` gives the low bit, `MASK` gives the occupied bit range.
- Repeated `TPH_ST_TABLE_0` through `TPH_ST_TABLE_63` entries each split a 16-bit register into lower and upper 8-bit entries.
- AER groups appear in parallel triplets: status, mask, and severity fields share the same bit positions.
- `ACS`, `PASID`, and `ARI` fields are relevant to PCIe isolation, address-space tagging, and alternative function routing behavior.
