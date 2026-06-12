# Chunk Research: chunk_1650d81ba8dc_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 29606-32057

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for PCIe/NBIO configuration-space register fields. There are no functions, structs, branches, loops, calls, allocations, locks, or direct register accesses in this range.

The range starts in the `BIF_CFG_DEV0_EPF1_0` endpoint-function block at lane 7 16 GT/s equalization fields, finishes EPF1 margining, VF resizable BAR, and readiness-time-reporting fields, then covers a complete `BIF_CFG_DEV0_EPF2_0` configuration block and most of the matching `BIF_CFG_DEV0_EPF3_0` block. It ends at the enhanced-capability-list fields for `BIF_CFG_DEV0_EPF3_0_PCIE_RTR_ENH_CAP_LIST`; EPF3 RTR data registers continue after the requested range.

The slice contains 2,132 `#define` lines: 1,066 shift constants and 1,066 mask constants. The visible prefixes are `BIF_CFG_DEV0_EPF1_0_*`, `BIF_CFG_DEV0_EPF2_0_*`, and `BIF_CFG_DEV0_EPF3_0_*`.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Each hardware field is represented by a `REGISTER__FIELD__SHIFT` constant and a `REGISTER__FIELD_MASK` constant. Callers combine these with companion address/base-index definitions from nearby generated NBIO headers.
- `BIF_CFG_DEV0_EPF1_0_LANE_7_EQUALIZATION_CNTL_16GT` through lane 15 expose downstream/upstream 16 GT/s TX preset fields. Lanes 0-6 are outside this chunk and lanes 7-15 are visible here with two 4-bit fields per lane: `DSP_16GT_TX_PRESET` at bits 3:0 and `USP_16GT_TX_PRESET` at bits 7:4.
- `BIF_CFG_DEV0_EPF1_0_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, and `MARGINING_PORT_STATUS` expose PCIe lane margining capability-list linkage, software-margining support, ready status, and software-ready status.
- `BIF_CFG_DEV0_EPF1_0_LANE_0_MARGINING_LANE_CNTL/STATUS` through lane 15 define the per-lane margining control/status layout. Each lane has receiver-number, margin-type, usage-model, and payload fields in both the control and status register variants.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VF_RESIZE_BAR_ENH_CAP_LIST` and `PCIE_VF_RESIZE_BAR1_CAP/CNTL` through BAR6 provide enhanced capability-list linkage, supported VF BAR sizes, BAR index, total BAR count, selected size, and upper supported-size fields.
- `BIF_CFG_DEV0_EPF1_0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2` expose readiness time reporting capability linkage plus reset, DL-up, FLR, D3hot-to-D0 timing fields and the RTR valid bit.
- `BIF_CFG_DEV0_EPF2_0_*` is a complete endpoint-function configuration block in this range. It covers standard PCI configuration header fields, command/status, revision/class/header/BIST, base addresses, adapter and ROM registers, capability pointers, interrupt fields, vendor and power-management capabilities, PCIe capability/device/link/device2/link2 controls and status, MSI/MSI-X, SATA vendor capability fields, vendor-specific enhanced capability fields, AER fields, BAR enhanced capability fields, power-budgeting, DPA, ACS, PASID, ARI, and RTR.
- `BIF_CFG_DEV0_EPF3_0_*` repeats the same generated layout as EPF2 through ARI control and the RTR enhanced capability list. The EPF3 RTR data registers are just beyond the end of this chunk.

## Control Flow and Programming Model

This header has no executable control flow. The programming model is implied by field names and by normal AMDGPU register-helper usage:

- Software elsewhere reads or writes PCI configuration-space registers by pairing address macros with these shift/mask constants, extracting fields as `(value & MASK) >> SHIFT` or composing updates as `(field << SHIFT) & MASK`.
- Standard PCI header fields imply enumeration and function setup flows: read vendor/device/class/revision/header identifiers, program command bits such as memory access and bus mastering, inspect status/error bits, and manage BAR and ROM base-address registers.
- PCIe capability fields imply link and device negotiation flows: inspect device/link capabilities, program device/link controls, poll status fields, and handle link-speed, width, ASPM, extended tag, atomic operation, ECRC, completion timeout, and link-equalization related fields.
- MSI/MSI-X fields imply interrupt configuration flows: enable MSI/MSI-X, program message addresses/data, select table and pending-bit-array BAR indicators/offsets, and use mask/pending registers.
- AER fields imply service flows for uncorrectable/correctable error status, masking, severity classification, first-error pointer, ECRC controls, header logs, and TLP prefix logs.
- DPA, power-budgeting, ACS, PASID, ARI, VF resizable BAR, margining, and RTR fields imply optional PCIe extended-capability programming in which software follows capability-list pointers, checks supported features, writes enable/control fields, then reads status or timing fields.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- EPF1 lane equalization state for lane 7-15 16 GT/s downstream/upstream TX presets.
- EPF1 margining state for capability-list linkage, margining ready/software-ready bits, software-margining capability, and per-lane receiver, margin type, usage model, payload, and mirrored status fields for lanes 0-15.
- EPF1 VF resizable BAR state for enhanced-capability header fields, per-BAR supported-size bitmaps, BAR index/total count, current size, and upper supported-size data.
- EPF1 RTR state for reset time, data-link-up time, FLR time, D3hot-to-D0 time, and valid indication.
- EPF2 and EPF3 standard PCI function identity/configuration state: vendor/device IDs, command enables, status flags, class-code bytes, cache-line/latency/header/BIST fields, BAR values, adapter ID, ROM base, capability pointer, interrupt line/pin, and legacy latency/min-grant fields.
- EPF2 and EPF3 PM capability state: capability-list linkage, version/PME support, D-state controls/status, PME enable/status, data select/scale, bridge extensions, and B2/B3 support.
- EPF2 and EPF3 PCIe capability state: capability-list linkage, device/port type, slot/interrupt message fields, device capability/control/status, link capability/control/status, second-generation device/link capabilities and controls, equalization phase status, target speed, de-emphasis, and compliance/preset-related fields.
- EPF2 and EPF3 interrupt state for MSI and MSI-X capability headers, message control, message addresses/data, masks/pending bits, table size, table BIR/offset, and PBA BIR/offset.
- EPF2 and EPF3 SATA/vendor-specific state for SATA capability fields, IDP index/data, vendor-specific enhanced capability header, and two vendor-specific data registers.
- EPF2 and EPF3 AER state for uncorrectable/correctable error status/mask/severity fields, advanced error capability/control bits, header log words, and TLP prefix log words.
- EPF2 and EPF3 optional PCIe extended-capability state for BAR sizing, power-budget data, dynamic power allocation substates, ACS capabilities/controls, PASID support/enables, ARI capabilities/controls, and RTR capability-list linkage.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the AMD generated ASIC register-header naming convention. It must be paired with companion NBIO 7.11.0 offset/base-index headers that define the actual addresses for `BIF_CFG_DEV0_EPF1_0`, `BIF_CFG_DEV0_EPF2_0`, and `BIF_CFG_DEV0_EPF3_0` registers.

Expected consumers are AMDGPU NBIO/PCIe configuration code and generated register tables that use offset, mask, and shift triples for read/modify/write operations. The chunk does not define legal enum values, reset defaults, access widths, write-one-to-clear behavior, capability offsets, sequencing rules, timing units, or clock/power prerequisites.

## Risks

- The constants directly define MMIO/config-space bit placement. A wrong shift or mask can corrupt adjacent PCI configuration fields, causing enumeration, BAR sizing, interrupt delivery, link training, power management, AER, ACS/PASID/ARI, or virtualization-related failures.
- The chunk starts mid-family: EPF1 lane 0-6 16 GT/s equalization fields are before line 29606. Instance-wide lane equalization analysis must include the previous chunk.
- The chunk ends before `BIF_CFG_DEV0_EPF3_0_RTR_DATA1` and `RTR_DATA2`, so EPF3 readiness-time-reporting is incomplete here even though EPF2 and EPF1 include the corresponding timing registers.
- Many fields are status, interrupt, clear, mask, pending, enable, capability, and control bits in adjacent positions. Callers must preserve unrelated bits and obey hardware-specific clear/ack or latch semantics that are not documented in this generated header.
- Repeated EPF2 and EPF3 register layouts invite generated-table or copy/paste drift. They appear structurally identical through the visible EPF3 range, but the final EPF3 RTR data fields require the next chunk for full comparison.
- Multi-bit selectors and values expose only position and width. Meanings for class-code values, PM states, device/link speeds, completion timeout encodings, BAR size encodings, DPA substates, PASID widths, ARI groups, margining types, receiver numbers, and RTR timing units must come from PCIe specifications, AMD hardware docs, or driver code.
- High-bit and full-width masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. Consumers should treat them as unsigned hardware bitfields and avoid signed-integer assumptions.

## Unresolved Cross-Chunk References

- Lines before 29606 contain the start of the EPF1 16 GT/s equalization lane sequence, including lane 0-6 definitions and immediately preceding EPF1 registers.
- Lines after 32057 continue the EPF3 RTR block with `BIF_CFG_DEV0_EPF3_0_RTR_DATA1` and `BIF_CFG_DEV0_EPF3_0_RTR_DATA2`, then begin the next address block for `BIF_CFG_DEV0_EPF4_0`.
- Adjacent chunks are needed to compare EPF1, EPF2, EPF3, and EPF4 generated layouts across the complete multi-function device.
- Companion NBIO 7.11.0 address and base-index headers are required to bind these field masks to actual register offsets.
- Driver source outside this header is required to resolve valid values, capability traversal, register access sequencing, write/clear semantics, virtualization use of VF resizable BAR fields, and how these masks are grouped into AMDGPU register tables.
