## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register bitfield mask/shift header. It contains no functions or runtime logic; its purpose is to give C preprocessor symbols for extracting, setting, and testing fields in NBIO/BIF PCIe configuration and GPU IOV registers.

Important visible symbol groups:

- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific capability fields, including interrupt enable/status masks for GFX/UVD/UVD1/VCE command complete, hang recovery, FLR-needed, VM-busy transitions, and HVVM mailbox transmit/receive events.
- `*_RESET_CONTROL`: exposes `SOFT_PF_FLR`, suggesting software-triggered PF FLR control.
- `*_HVVM_MBOX_DW0/DW1/DW2`: hypervisor/VM mailbox layout. `DW0` carries selected `VF_INDEX`, transmit/receive message nibbles, valid/ack bits. `DW1` maps ack/valid bits for `VF0` through `VF15`; `DW2` maps `VF16` through `VF30` plus PF ack/valid.
- `*_CONTEXT`, `*_TOTAL_FB`, `*_OFFSETS`, `*_REGION`, `*_P2P_OVER_XGMI_ENABLE`, `*_VF*_FB`: GPU virtualization resource layout: context size/location/offset, framebuffer available/consumed, scheduler offsets, region limits, P2P-over-XGMI enable bits, and per-VF framebuffer size/offset for `VF0` through `VF30`.
- `*_UVDSCH_DW*`, `*_VCESCH_DW*`, `*_GFXSCH_DW*`, `*_UVD1SCH_DW*`: opaque 32-bit scheduler dwords for video, encode, graphics, and second UVD scheduling state.
- `BIF_CFG_DEV0_EPF1_1_*`: PCI configuration-space fields for endpoint/function 1, including vendor/device IDs, command/status, class/revision/header/BIST, BARs, subsystem IDs, ROM BAR, capability pointers, MSI/MSI-X, PCIe capabilities, AER, VC, ACS, ATS, PRI/page request, PASID, SR-IOV, TPH, DLF, 16GT PHY/equalization, margining, resizable BAR, and VF resizable BAR capability fields.

Dependencies are entirely macro consumers: driver code must pair these `__SHIFT` and `_MASK` constants with the corresponding register address definitions from related ASIC headers. The naming convention encodes register block, register, field, and whether the symbol is a bit shift or mask. No types, inline helpers, or include dependencies are visible in this chunk.

Integration role: this file is ABI/binary-tooling relevant because it is the symbolic map between driver code and hardware register layouts. Consumers use these constants to construct MMIO/config-space register values without hardcoded bit positions. The EPF1 section mirrors PCIe capability structures closely, while the GPUIOV section is AMD-specific virtualization plumbing for SR-IOV/VF resource management and mailbox signaling.

Risks:

- The chunk starts mid-definition and ends mid-symbol, so this is not a complete file view.
- Copy/paste or generator errors in masks/shifts would directly corrupt hardware programming.
- Several names are highly repetitive, especially per-lane, per-BAR, and per-VF fields; off-by-one usage is easy.
- Some masks use `L`-suffixed constants such as `0x80000000L`; signedness/width assumptions should be handled carefully in consumers.
- Status, mask, and severity registers have nearly identical names; code should avoid mixing `_STATUS_MASK`, `_MASK_MASK`, and `_SEVERITY_MASK`.

Study notes: treat this as register schema, not business logic. Read by grouping prefixes: first identify the register name before the double-underscore field separator, then pair `FIELD__SHIFT` with `FIELD_MASK`. For GPU virtualization, focus on the mailbox, VF framebuffer, SR-IOV, PASID/ATS/PRI, and P2P-over-XGMI groups. For PCIe behavior, compare the field names against PCIe capability structure concepts: command/status, link caps/control/status, AER, ACS, ATS, PRI, PASID, MSI/MSI-X, and SR-IOV.
