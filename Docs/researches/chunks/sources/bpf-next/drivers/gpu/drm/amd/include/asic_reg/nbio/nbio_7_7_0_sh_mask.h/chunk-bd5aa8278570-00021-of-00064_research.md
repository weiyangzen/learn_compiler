## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Partial view of an AMDGPU NBIO 7.7.0 register shift/mask header. This chunk is entirely preprocessor definitions for decoding and composing PCIe/NBIO configuration register fields; it contains no functions, types, control flow, or runtime logic.

Purpose: provide symbolic bit positions and masks for NBIO/BIF PCIe config-space fields. The visible area covers the tail of `BIF_CFG_DEV0_EPF0_0` lane margining and GPU IOV/VF resizable BAR fields, then starts full address blocks for `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`.

Important symbol groups:
- `*_LANE_*_MARGINING_LANE_CNTL` / `*_STATUS`: per-lane PCIe margining fields for receiver number, margin type, usage model, and payload.
- `*_PCIE_VF_RESIZE_BAR*_CAP/CNTL`: VF resizable BAR supported-size and selected-size fields for BAR1-BAR6.
- `*_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific capability fields, including SR-IOV shadow state, soft PF FLR, hypervisor/VF mailbox bits, context, total framebuffer, per-VF framebuffer size/offset, and scheduler dwords for UVD/VCE/GFX.
- `BIF_CFG_DEV0_EPF1_0_*`: endpoint function 1 PCI config header fields, standard PCIe capabilities, MSI/MSI-X, AER, BAR sizing, power budget/DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16GT PHY/equalization, margining, and VF resizable BAR fields.
- `BIF_CFG_DEV0_EPF2_0_*`: beginning of endpoint function 2 definitions, including common PCI config header, PMI, USB-like fields `SBRN`, `FLADJ`, `DBESL_DBESLD`, and the start of PCIe capability list fields.

Dependencies and integration role: this header is meant to be included by AMDGPU/NBIO code that reads or writes MMIO/config-space registers. Each field appears as paired `__SHIFT` and `_MASK` macros, allowing call sites to isolate values with `(reg & MASK) >> SHIFT` or compose values with `(value << SHIFT) & MASK`. The names encode hardware block, function, register, and field, making it ABI/binary-tooling relevant for register dumps, debug tooling, firmware coordination, SR-IOV virtualization, and low-level PCIe bring-up.

Risks:
- These constants must exactly match hardware register specifications; incorrect masks/shifts can silently corrupt PCIe configuration, SR-IOV state, BAR sizing, error reporting, or link training behavior.
- Repetitive generated definitions create high copy/paste risk, especially lane-indexed and VF-indexed macros.
- Several fields use all-ones masks such as `0xFFFFFFFFL`; consumers must still respect register access width and hardware side effects.
- Some visible names contain double `MASK_MASK` forms for error-mask registers, likely generated from field names ending in `_MASK`; this is syntactically valid but easy to misuse in hand-written code.
- The chunk ends mid-definition at `BIF_CFG_DEV0_EPF2_0_PCIE_CAP_LIST__NEXT_PTR_MASK`, so no conclusion should be drawn about the rest of EPF2 coverage from this view alone.

Study notes: read this as generated register metadata, not algorithmic code. Useful patterns are the consistent `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming, repeated lane blocks from 0-15, and repeated BAR/VF structures. For compiler or parser exercises, this file is a stress case for large macro tables, long identifiers, repeated schema-derived declarations, hexadecimal integer suffixes, and comments that delimit logical register groups/address blocks.
