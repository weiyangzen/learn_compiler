# Chunk Research: chunk_3f07fdda9266_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 17042-19465

## Scope and Purpose

This chunk is a generated AMD NBIO 7.4 register bitfield mask header segment. It contains only C preprocessor constants: `_SHIFT` and `_MASK` macros for PCI configuration-space register fields. There are no functions, types, executable statements, inline helpers, include directives, or compile-time conditionals in this range.

The visible register coverage is SR-IOV virtual-function PCIe configuration metadata for `BIF_CFG_DEV0_EPF0`:

- Tail of the `VF12_0` PCIe capability block, starting in the middle of `DEVICE_CAP2`.
- Full `VF13_0` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`.
- Full `VF14_0` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf14_bifcfgdecp`.
- Most of the `VF15_0` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, ending at the first `PCIE_ATS_CAP__INVALIDATE_Q_DEPTH__SHIFT` macro.

The macros provide symbolic bit positions and bit masks for code that reads, writes, decodes, or constructs values in PCIe configuration registers exposed by AMDGPU NBIO/BIF hardware.

## APIs and Exports

The chunk exports preprocessor macro APIs, not C symbols. Each macro name follows this schema:

`<REGISTER_NAME>__<FIELD_NAME>__SHIFT`
`<REGISTER_NAME>__<FIELD_NAME>_MASK`

Primary exported register groups visible here include:

- PCI base configuration identifiers and controls: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code fields, cache-line/latency/header/BIST, BARs, ROM base address, capability pointer, and interrupt line/pin for `VF13_0`, `VF14_0`, and `VF15_0`.
- PCIe capability structures: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X capability structures: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending fields, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe vendor-specific and advanced error reporting structures: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status and masks, severity, advanced error capability/control, header logs, and TLP prefix logs.
- Translation and routing capability structures: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL` where complete in this chunk.

All constants use hexadecimal integer literals with `L` suffixes. Field widths are encoded in masks; field positions are encoded in `_SHIFT` values. Consumers are expected to combine these with register values, usually by masking and shifting.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors the hardware register layout:

1. Finish the `VF12_0` extended PCIe capability and interrupt/error-reporting fields.
2. Start the `VF13_0` address block and emit a complete PCI config-space field map from identity/control registers through MSI/MSI-X, PCIe extended capabilities, AER, ATS, and ARI.
3. Repeat the same generated layout for `VF14_0`.
4. Start and mostly repeat the same layout for `VF15_0`, ending before the ATS/ARI tail is complete.

Within each register comment section, `_SHIFT` macros appear before the corresponding `_MASK` macros. Multi-bit fields, such as PCIe device payload sizes, link widths/speeds, capability next pointers, MSI vector counts, BAR values, and error fields, expose masks spanning the relevant bit ranges. Single-bit flags expose one-bit masks.

## State and Data Model

The chunk has no mutable software state. Its data model is a static register-field vocabulary for NBIO/BIF PCIe virtual functions.

Important repeated state represented by the macros includes:

- PCI command/status enablement and reporting bits, including memory/IO/bus-master controls, parity/SERR behavior, capability-list status, interrupt status, and error status flags.
- PCIe device and link capabilities/control/status, including payload and read-request sizing, relaxed ordering, no-snoop, completion timeout, ARI forwarding, AtomicOp controls, ID-based ordering, LTR, OBFF, 10-bit tag support, link speed/width, training status, equalization status, and downstream presence.
- MSI and MSI-X interrupt state, including enable flags, vector count fields, 64-bit address support, per-vector masking capability, table/PBA BAR indicators, offsets, mask bits, and pending bits.
- AER state, including uncorrectable and correctable error status, masks, severity configuration, first-error pointer, ECRC capability/enable bits, header-log fields, and TLP-prefix logs.
- ATS/ARI capability and control state for address translation and alternative routing where the visible chunk includes those sections.

## Dependencies and Integration

This chunk depends on the surrounding header for context, include guards, register address definitions, and adjacent virtual-function blocks. By itself it only supplies field masks and shifts; register offsets and typed access helpers are outside this line range.

Expected downstream dependencies are AMDGPU/NBIO register-access code paths that include this generated `asic_reg` header and use these names with common register helpers. The chunk does not include those helpers, but the macro naming convention matches AMD GPU driver generated headers where register values are accessed through separate `*_offset.h`, `*_d.h`, or driver helper APIs.

The definitions also depend on PCI/PCIe architectural semantics. Many field names map directly to standard PCIe capability, MSI/MSI-X, AER, ATS, and ARI fields. The hardware-specific dependency is the duplicated `BIF_CFG_DEV0_EPF0_VF*_0` namespace for individual SR-IOV virtual functions.

## Risks and Edge Cases

- The chunk begins mid-register: lines before 17042 contain the initial `VF12_0_DEVICE_CAP2` shift definitions and part of its mask set. Any per-file synthesis must merge this with the previous chunk to avoid treating the `VF12_0` block as incomplete.
- The chunk ends mid-register family: `VF15_0_PCIE_ATS_CAP` starts at line 19464 and only `INVALIDATE_Q_DEPTH__SHIFT` is visible before the chunk boundary. Its remaining fields and the later `ATS_CNTL`/`ARI` sections continue in the next chunk.
- Because the file is generated and highly repetitive, copy/generation drift is a realistic risk. A wrong VF index, field name, shift, or mask would compile cleanly but decode or program the wrong register bits.
- Masks use the `L` suffix. On normal kernel-supported C targets this is expected, but consumers should still treat these as fixed-width register constants and avoid sign-extension surprises when combining high-bit masks with narrower or signed temporaries.
- Several fields are reserved or full-width passthrough values. Consumers must preserve reserved bits according to the hardware programming model; these macros only expose positions and masks, not read-modify-write policy.
- Adjacent VF blocks are structurally identical. Any code assuming contiguous arrays of VFs must rely on register address definitions outside this chunk, not on these mask macros alone.

## Unresolved Cross-Chunk References

- `VF12_0_DEVICE_CAP2` starts before line 17042. This chunk contains its tail masks and then continues through the rest of `VF12_0`; previous chunk context is needed for the first `DEVICE_CAP2` shift definitions and the beginning of the VF12 register set.
- The `VF12_0` address-block comment is not visible in this range. Its parent address block and earlier base PCI config registers must be resolved from an earlier chunk.
- `VF15_0_PCIE_ATS_CAP` is incomplete at line 19465. The following chunk should contain the remaining ATS capability masks, `VF15_0_PCIE_ATS_CNTL`, and likely the `VF15_0` ARI capability/control tail.
- Register address/offset macros for all names in this chunk are not visible here and are likely in neighboring generated headers or earlier/later sections of the same generated ASIC register set.
- The actual read/write call sites are outside this chunk, so this report cannot confirm which of these VF12-VF15 fields are actively used by runtime AMDGPU code versus generated for completeness.
