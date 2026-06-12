# Chunk Research: chunk_161454591ad7_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 61061-63541

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains only preprocessor constants and register grouping comments: 2,120 `#define` lines in the requested range, all following the generated `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` pattern. There are no functions, types, variables, include directives, preprocessor conditionals, or executable statements inside this slice.

The range starts in the middle of the `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` group: the first visible line is the `FATAL_ERR_EN_MASK`, so the corresponding comment and earlier shift/mask fields for `CORR_ERR_EN` and `NON_FATAL_ERR_EN` are in the previous chunk. The slice then covers the remainder of the DEV0 EPF6 PCIe capability and enhanced capability fields, a full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` block for DEV0 EPF7, and the beginning of `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`. It ends at the first shift definition for `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3`, so that register's mask and later DEV1 EPF0 registers continue in the next chunk.

## APIs And Data Contract

The exposed API is a set of C preprocessor symbols consumed by AMD register helper macros. Names encode both the register and field:

- `REGISTER__FIELD__SHIFT`: low bit position of `FIELD` in `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned bit mask for `FIELD`.

This file supplies field layout metadata only. It does not define register addresses, accessors, access permissions, reset values, ordering rules, or polling logic. Consumers are expected to combine these symbols with companion address headers and token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN`, `FD`, or CGS-style field helpers.

The visible API surface is dominated by PCI/PCIe configuration-space layouts for NBIO BIF functions:

- Tail of `BIF_CFG_DEV0_EPF6_0_*`: PCIe device/link capabilities and control, MSI/MSI-X, vendor-specific and advanced error reporting enhanced capabilities, BAR enhanced capability, power budget, dynamic power allocation, ACS, PASID, ARI, TPH requester, and TPH steering table fields.
- Complete `BIF_CFG_DEV0_EPF7_0_*`: standard PCI header fields, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific/AER/BAR/power/DPA/ACS/PASID/ARI/TPH enhanced capabilities, and TPH steering tables 0-63.
- Beginning of `BIF_CFG_DEV1_EPF0_0_*`: standard PCI header fields through `BASE_ADDR_3`, with the final register split at the chunk boundary.

Because the macros are textual contracts, exact generated names matter as much as numeric values. A typo in an endpoint/function prefix such as `DEV0_EPF6`, `DEV0_EPF7`, or `DEV1_EPF0` can select a different PCI function while still compiling if a similarly named macro exists.

## Control Flow

There is no local control flow. Runtime behavior is created elsewhere when AMD GPU driver code includes this header and expands register/field tokens into masks and shifts. The implied external flow is:

1. Driver code selects a BIF/NBIO PCI configuration register using a companion address definition.
2. A register helper expands a register token and field token into this chunk's `__SHIFT` and `_MASK` symbols.
3. The helper composes, extracts, or read-modify-writes the register value.
4. Hardware state changes or reports status for PCIe link control, errors, MSI/MSI-X, BARs, DPA, ACS, PASID, ARI, TPH, or standard PCI configuration fields.

This chunk does not encode reset sequencing, FLR timing, PCIe link retraining waits, error clear semantics, capability-list traversal, MSI/MSI-X programming order, or security policy for ACS/PASID/ARI/TPH. Those behaviors must be implemented by consumers outside this header.

## State And Semantics

The state represented here is hardware register layout, not software storage. Every macro maps a named hardware bitfield to a bit position and mask.

The DEV0 EPF6 portion starts with the remainder of `DEVICE_CNTL`, including fatal/user-reporting, relaxed ordering, max payload size, extended tag, phantom function, AUX power PM, no-snoop, max read request size, and FLR initiation masks. It continues with device and link status/capability fields: current/negotiated link speed and width, link training, slot clock, data-link active, equalization phase status, target speed, compliance, deemphasis, transmitter margin, and autonomous speed/width controls. Device capability 2 and control 2 expose completion timeout, ARI, AtomicOp, IDO, LTR, OBFF, ten-bit tag, emergency power reduction, end-to-end TLP prefix, and FRS-related fields.

The interrupt capability groups define MSI and MSI-X metadata. MSI fields include capability-list IDs/pointers, enable, multi-message capable/enable, 64-bit address capability, per-vector masking capability, message address/data, mask, and pending bits. MSI-X fields include table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset. These fields are register layout only; this slice does not describe how vectors are allocated or synchronized.

The AER groups cover uncorrectable error status, mask, severity, correctable error status, correctable error mask, and AER capability/control fields. Visible uncorrectable bits include data link protocol, surprise down, poisoned TLP, flow control protocol, completion timeout, completer abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, uncorrectable internal error, MC blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned TLP egress blocked. Correctable bits include receiver error, bad TLP, bad DLLP, replay rollover, replay timeout, advisory non-fatal, correctable internal error, header log overflow, and reserved fields.

The enhanced capability groups provide capability list headers with `CAP_ID`, `VERSION`, and `NEXT_PTR` fields, plus feature-specific layouts. BAR enhanced capability fields describe BAR size support and BAR control/index/write-enable/size/state. Power budget fields expose data select, base power, scale, PM substate, power rail, and system allocation. DPA fields describe substate count, transition latency unit/value, power allocation scale, substate status/control, and per-substate allocation bytes. ACS, PASID, ARI, and TPH requester fields describe feature capabilities and control enables. TPH steering table entries 0-63 each split a 16-bit register into lower and upper 8-bit steering table entries.

The DEV0 EPF7 block mirrors the same PCI/PCIe layout at a different endpoint/function prefix and is complete within this chunk. It begins with standard PCI configuration fields such as vendor ID, device ID, command, status, revision/class codes, cache line, latency, header/BIST, BAR1-BAR6, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and grant/latency. It then repeats the PM, PCIe, MSI/MSI-X, vendor-specific, AER, BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester/steering table layouts seen for EPF6.

The DEV1 EPF0 block starts a new address block near the end of the range. Only the standard PCI header portion is visible through `BASE_ADDR_3__BASE_ADDR__SHIFT`; its later BAR masks and capability structures are unresolved in this chunk.

## Dependencies

This chunk depends on the rest of `nbio_7_2_0_sh_mask.h` for file guards, licensing, complete generated context, and adjacent register groups split by the requested range. It also depends on companion NBIO 7.2.0 address headers that define the actual register offsets or indices for the `BIF_CFG_*` register tokens. This `_sh_mask` file does not say where registers live.

Visible address-block comments identify two complete or partial local namespaces:

- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, fully represented from standard PCI header through TPH steering table 63.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, introduced near the end and only partially represented.

The DEV0 EPF6 namespace is already active before this chunk starts, so its address-block comment and earlier standard PCI/PM capability fields are outside the range. Shared consumer code may rely on regular macro naming across EPF6, EPF7, and DEV1 EPF0; this chunk shows that regularity but cannot prove all address mappings or all functions are enabled on every ASIC.

## Risks And Edge Cases

- The chunk boundaries split register definitions. `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` begins before line 61061, and `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` continues after line 63541.
- Generated repetition is dense. EPF6 and EPF7 use nearly identical field layouts with different prefixes, so copy/paste or token-pasting mistakes can affect the wrong endpoint/function.
- Shift/mask pairs must remain aligned. Multi-bit fields such as payload size, link width, BAR size, power-budget values, DPA latency, PASID execution/privileged mode, and TPH steering entries rely on consumers passing values already bounded to the field width.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` are register bit patterns with an `L` suffix. Consumer code should avoid treating them as signed arithmetic values.
- Access semantics are not encoded. Status and error fields may be read-only, sticky, write-one-to-clear, self-clearing, or hardware-updated, but this header exposes only bit positions.
- Configuration fields with side effects, such as `INITIATE_FLR`, link retrain/disable, MSI/MSI-X enable, AER masks/severity, ACS/PASID/ARI controls, and TPH requester enables, likely require external sequencing and policy checks.
- Reserved fields are explicitly present in several groups. The header does not protect consumers from writing nonzero reserved bits during manual bit composition.
- Capability-list `NEXT_PTR` fields describe PCI configuration structure chaining, but this chunk does not prove the actual runtime layout or which capabilities firmware/hardware exposes as enabled.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` comment and its earlier shift/mask definitions, including the first error-enable fields that precede `FATAL_ERR_EN_MASK`.
- The previous chunk also contains DEV0 EPF6 standard PCI header, vendor capability, power-management capability, and early PCIe capability context before `DEVICE_CNTL`.
- The next chunk is needed for the `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3__BASE_ADDR_MASK` definition and the remainder of the DEV1 EPF0 standard PCI header and capability structures.
- Companion NBIO 7.2.0 address headers are required to bind each `BIF_CFG_*` token to an actual register address or index.
- Runtime consumers are outside this slice, so programming order for PCIe link control, FLR, MSI/MSI-X setup, AER handling, BAR sizing/control, DPA, ACS, PASID, ARI, and TPH steering cannot be proven from this chunk alone.
- The generator or authoritative hardware register specification that produced this header is not visible here, so semantic meaning beyond field names and bit positions remains externally defined.
