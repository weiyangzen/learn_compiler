# Chunk Research: chunk_bf9fc9e7110e_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 59062-61496

## Scope

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It contains preprocessor constants only: 2,138 `#define` lines, split into 1,068 `__SHIFT` macros and 1,070 `_MASK` macros, plus register/address-block comments. There are no C functions, structs, enums, runtime branches, storage objects, or direct MMIO operations in this range.

The visible API is a compile-time register-field namespace for NBIO/BIF PCI configuration space. Macro names follow the pattern `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`, where `VF<n>` identifies a virtual function in the endpoint function's PCIe configuration decode block.

The slice starts inside `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`, covers the tail of VF1 advanced PCIe capability definitions, full VF2, VF3, and VF4 blocks, and begins VF5 through `DEVICE_CAP`. It ends on the `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` comment; that register's field definitions begin after this chunk.

## APIs And Register Blocks

### VF1 Tail

Lines 59062-59241 finish the visible VF1 PCIe advanced-error and optional capability area:

- `PCIE_UNCORR_ERR_MASK`: most uncorrectable error mask fields are visible, but the `DLP_ERR_MASK` and `SURPDN_ERR_MASK` shifts are immediately before this chunk.
- `PCIE_UNCORR_ERR_SEVERITY`: severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, atomic-op egress blocking, and TLP-prefix blocked errors.
- `PCIE_CORR_ERR_STATUS` and `PCIE_CORR_ERR_MASK`: correctable error status/mask fields for receiver error, bad TLP/DLLP, replay rollover, replay timeout, advisory nonfatal error, internal correctable error, and header-log overflow.
- `PCIE_ADV_ERR_CAP_CNTL`: first-error pointer, ECRC generation/check capability and enables, multiple-header-record support, TLP prefix log presence, and completion-timeout logging capability.
- Header and prefix logs: `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`, each exposing full-width payload fields.
- ATS and ARI extended capabilities: capability-list headers, ATS queue/alignment/global-invalidate fields, ATS control fields, ARI capability bits, ARI next-function number, and ARI control/function-group fields.

### VF2, VF3, And VF4 Complete Blocks

Lines 59244-61329 define three repeated complete virtual-function blocks:

- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp`
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp`

Each block has the same visible register-field API:

- Basic PCI configuration header: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: MSI capability list/control, MSI message address/data/mask/pending registers for 32-bit and 64-bit forms, MSI-X capability list/control, MSI-X table, and MSI-X pending-bit-array pointers.
- Vendor-specific and AER capability fields: vendor-specific enhanced capability list/header/scratch registers, advanced-error-reporting enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- ATS and ARI capability fields: ATS enhanced capability list/capability/control and ARI enhanced capability list/capability/control.

The repeated definitions are structurally identical across VF2, VF3, and VF4 in this chunk. They differ only by the `VF2`, `VF3`, or `VF4` macro namespace.

### VF5 Start

Lines 61332-61496 start `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf5_bifcfgdecp`. The visible VF5 fields include the basic PCI configuration header through `DEVICE_CAP`:

- Device identity and command/status fields: vendor/device IDs, command enables, interrupt disable, PCI status and error bits.
- Class/revision/header fields: revision ID nibbles, programming interface, subclass, base class, cache-line size, latency timer, header type, and BIST fields.
- BAR and pointer fields: base address registers 1-6, CardBus CIS pointer, subsystem vendor/device ID via `ADAPTER_ID`, ROM base address, capability pointer, interrupt line/pin, minimum grant, and maximum latency.
- Beginning of PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, and `DEVICE_CAP`, including max payload support, phantom function support, extended tag support, acceptable L0s/L1 latency, role-based error reporting, captured slot power limit/scale, and FLR capability.

`VF5_0_DEVICE_CNTL` is named by the final comment only; all of its fields are outside this chunk.

## Control Flow

There is no executable control flow. Runtime behavior is indirect:

1. AMDGPU/NBIO source includes this header alongside the matching NBIO offset header.
2. Register helper macros token-paste a register name and field name into the generated `__SHIFT` and `_MASK` constants.
3. Runtime code uses the constants to compose or extract bitfields while reading or writing NBIO/BIF PCI configuration registers.

The hardware flows represented by field names include PCI command enablement, PCI status/error reporting, PCIe device/link capability discovery, link control/status, advanced error reporting, MSI/MSI-X interrupt routing, vendor-specific scratch/configuration, ATS translation control, and ARI function grouping. Sequencing, polling, reset behavior, write-one-to-clear behavior, and legal field encodings are not encoded in this header.

## State

The chunk defines immutable compile-time constants. The mutable state represented by the constants lives in hardware registers and falls into these groups:

- PCI configuration state: command bits for IO, memory, bus mastering, SERR, fast back-to-back behavior, and interrupt disable; base address and ROM address fields; subsystem IDs; header and class code fields.
- PCI/PCIe status state: interrupt status, parity and abort status, system error, readiness, link speed/width/training, data link active, link bandwidth management, equalization, crosslink, downstream component presence, and DRS message status.
- PCIe capability/control state: payload size, read request size, relaxed ordering, extended tag, no-snoop, FLR initiation, completion timeout, ARI forwarding, atomic operation controls, ID-based ordering, LTR, emergency power reduction, ten-bit tag enablement, OBFF, TLP prefix blocking, and link compliance/retraining controls.
- Interrupt state: MSI enable/multiple-message/64-bit/vector-mask fields, MSI message address/data/mask/pending registers, MSI-X table size, function mask, enable, table pointer, and PBA pointer.
- Error state: AER uncorrectable/correctable status, masks, severities, first-error pointer, ECRC generation/check enablement, header log words, and TLP prefix log words.
- Translation and function-routing state: ATS invalidate queue depth, page-aligned request, global invalidate support, STU, ATC enable, ARI function-group capability/enable, and next-function number.

All state meaning is dependent on the hardware register specification and on consumers using the correct register width, offset, and instance namespace.

## Dependencies

- The constants depend on the matching NBIO 2.3 offset header, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`, for actual register addresses. This file supplies bit positions and masks only.
- Direct includers visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Runtime use depends on AMDGPU register helper conventions for BIF/NBIO MMIO or config-space access. Those helpers provide typing, masking, shifting, and access sequencing that this generated header does not provide.
- The VF blocks depend on consistent generated naming across offset, mask/shift, and any default-value headers. The visible repetition across VF2/VF3/VF4 indicates this file should be regenerated from AMD's ASIC register database rather than manually edited.
- The chunk depends on adjacent chunks for complete VF1 and VF5 boundary registers.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently address the wrong hardware bit while compiling successfully.
- Shift/mask pairing must remain exact by register and field name. This is especially important for fields whose semantic names already include `MASK`, creating macro names such as `...__DLP_ERR_MASK_MASK`.
- The VF2, VF3, and VF4 blocks are highly repetitive. Copy/generation drift in one VF namespace could affect only one virtual function and be hard to notice in generic code.
- Several fields are status, clear, enable, mask, severity, or control bits with likely hardware side effects. This header cannot express write-one-to-clear behavior, read side effects, self-clearing controls, or required update ordering.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` are intentional register layouts. Consumers must use unsigned-width-safe register operations and avoid ad hoc signed arithmetic.
- PCIe AER, ATS, ARI, MSI/MSI-X, FLR, atomic-op, and link-control fields can affect virtualization, interrupt delivery, DMA visibility, and link behavior. Incorrect use can cause intermittent device errors rather than obvious build failures.
- Manual edits are high risk because every VF instance and the matching offset definitions must remain synchronized.

## Unresolved Cross-Chunk References

- The chunk begins after the first two `VF1_0_PCIE_UNCORR_ERR_MASK` shift definitions. `DLP_ERR_MASK__SHIFT` and `SURPDN_ERR_MASK__SHIFT` are at lines 59060-59061, outside this chunk, while their masks are visible inside this chunk.
- The previous chunk contains earlier VF1 registers, including the preceding `PCIE_UNCORR_ERR_STATUS` block and the start of `PCIE_UNCORR_ERR_MASK`.
- The next chunk begins with `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` field definitions. This chunk contains only the comment for that register at line 61496.
- The remainder of VF5, later VF blocks if present, and any closing include-guard context are outside this range.
- This chunk cannot verify that every visible shift/mask macro has a matching register offset in `nbio_2_3_offset.h`; that requires cross-file generated-header validation.
- Runtime semantics for PCIe configuration access, SR-IOV virtual-function enumeration, AER handling, MSI/MSI-X setup, ATS/ARI enablement, and NBIO-specific sequencing must be resolved in AMDGPU/NBIO source files that consume these macros.
