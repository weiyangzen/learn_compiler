## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial view of an AMD GPU NBIO 7.2.0 register shift/mask header. This chunk is entirely preprocessor metadata: `#define` constants describing bit shifts and masks for PCIe/BIF configuration registers. It contains no functions, structs, control flow, or runtime logic.

Purpose: provide field extraction/update constants for NBIO/BIF PCIe config-space registers, especially per-lane PCIe margining/equalization, resizable BARs, SR-IOV/VF state, vendor-specific GPU IOV capability blocks, mailbox flags, error reporting, MSI/MSI-X, ACS/ATS/PRI/PASID, multicast, LTR, ARI, TPH, DLF, and 16GT PHY capability/status registers.

Important visible symbol families:
- `BIF_CFG_DEV0_EPF0_LANE_{4..15}_MARGINING_LANE_{CNTL,STATUS}__...`: per-lane receiver number, margin type, usage model, and payload fields.
- `BIF_CFG_DEV0_EPF0_PCIE_VF_RESIZE_BAR{1..6}_{CAP,CNTL}__...`: virtual-function resizable BAR capability/control fields.
- `BIF_CFG_DEV0_EPF0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV VSEC fields, SR-IOV shadow state, interrupt enable/status bits, soft PF FLR control, HVVM mailbox data/ack/valid bits, context/FB-region accounting, P2P-over-XGMI enablement, per-VF framebuffer size/offset fields for VF0 through VF30, and scheduler DWORD windows for UVD/UVD1/VCE/GFX.
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`: visible transition into EPF1 config-space register definitions.
- `BIF_CFG_DEV0_EPF1_*`: PCI config header fields, standard capability lists, PCIe capability/control/status, AER status/mask/severity/log registers, BAR resizing, power budgeting, DPA, secondary PCIe, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY, and margining definitions.

Configuration pattern: every register field is represented by a `__SHIFT` and a `__MASK`, with masks using integer literals suffixed by `L`. Many repeated lane/VF/register groups share identical layouts, making the file suitable for generated register access macros elsewhere. Full-width fields use `0xFFFFFFFFL`; 16-bit PCI config fields often use `0xFFFFL`; single-bit controls use the corresponding bit mask.

Dependencies/integration role: this header is meant to be included by AMD DRM kernel driver code that reads or writes ASIC registers. It does not include dependencies in the visible chunk, but consumers likely combine these masks/shifts with register address headers and read-modify-write helpers. The constants are ABI/hardware-contract relevant: changing them changes how driver code interprets PCIe/NBIO hardware state.

Risks:
- The chunk starts mid-token (`define ...`) and ends mid-definition, so this is not a complete syntactic view.
- These constants are repetitive and generated-looking; manual edits risk one-lane or one-VF copy/paste drift.
- Incorrect masks/shifts can silently corrupt PCIe config fields, especially SR-IOV, mailbox, interrupt, FLR, AER, BAR sizing, and ATS/PASID controls.
- Some names contain duplicated words such as `..._MASK_MASK`, reflecting field names that themselves include `MASK`; consumers must use the exact generated symbol names.

Study notes: read this as hardware register schema, not executable logic. Group symbols by prefix (`EPF0` vs `EPF1`, capability block, lane number, VF number) and verify mask/shift pairs together. For behavioral understanding, inspect the driver call sites that use these constants with NBIO register access helpers; this chunk alone only defines bit layouts.
