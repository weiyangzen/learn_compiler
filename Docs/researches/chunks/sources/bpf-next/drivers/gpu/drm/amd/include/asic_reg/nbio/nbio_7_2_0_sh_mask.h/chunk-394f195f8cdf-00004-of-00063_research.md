## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a hardware register field-definition header for AMD NBIO 7.2.0 PCIe/BIF configuration space. It contains only preprocessor constants: each register field has a `__SHIFT` value and a corresponding `_MASK`, intended for bit extraction and bitfield composition in driver code.

Important visible symbol groups:

- `BIF_CFG_DEV0_EPF1_LANE_[4-15]_MARGINING_LANE_{CNTL,STATUS}`: per-lane PCIe margining control/status fields. Each lane repeats receiver number, margin type, usage model, and payload fields with masks `0x0007`, `0x0038`, `0x0040`, and `0xFF00`.
- `BIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR*`: VF resizable BAR capability/control definitions for BAR1 through BAR6, including BAR index, total number, selected size, and upper supported-size bits.
- `BIF_CFG_DEV0_EPF1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV*`: GPU I/O virtualization VSEC fields, including SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/UVD1/VCE events, FLR reset control, HVVM mailbox registers, context/FB allocation, P2P-over-XGMI enablement, VF framebuffer size/offset entries for VF0 through VF30, and scheduler data words.
- `BIF_CFG_DEV0_EPF2_*`: begins a new address block, `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, defining conventional PCI config header fields, PCIe capability fields, MSI/MSI-X, AER, resizable BAR, power budgeting, DPA, ACS, PASID, ARI, TPH requester capability, and TPH steering-table entries.
- `BIF_CFG_DEV0_EPF3_*`: begins a third endpoint-function block with the same conventional PCI/PCIe capability layout as EPF2; the chunk ends while defining `BIF_CFG_DEV0_EPF3_LINK_CNTL`.

Dependencies are purely textual: this header depends on the C preprocessor and consumers that know the register addresses from companion headers or tables. It does not define addresses, functions, structs, enums, or inline helpers in this chunk. Integration is through AMDGPU/NBIO register access code that reads or writes registers and applies these masks/shifts to isolate fields.

Risks and maintenance concerns:

- The file appears generated or mechanically derived from hardware specs; manual edits are high risk because a single wrong mask/shift can misprogram PCIe capability, virtualization, interrupt, BAR, or error-reporting behavior.
- Repeated EPF and VF patterns are easy to misread. EPF1 contains GPUIOV/VF-specific definitions, while EPF2 and EPF3 expose broader PCIe config capability sets.
- Several masks use `L` suffix constants; consumers should ensure the target type is wide enough before shifting/composing values, especially for `0x80000000L` and `0xFFFFFFFFL`.
- This chunk starts mid-file and ends mid-definition, so include guards, generation comments, address definitions, and complete EPF3 coverage are not visible here.

Study notes: read the macro names structurally: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-positioned mask. For repeated tables such as VF framebuffer or TPH entries, the numeric suffix identifies the VF/table slot, while the field layout remains constant.
