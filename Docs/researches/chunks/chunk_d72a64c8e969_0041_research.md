# Chunk Research: chunk_d72a64c8e969_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 97060-99479

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` macros and matching `_MASK` macros for PCIe bridge configuration spaces. There are no functions, structs, enums, include directives, conditionals, or executable C statements in this range.

The range starts inside the `BIFPLR4_1_SSID_CAP` group, then covers a large set of `BIFPLR4_1` PCIe capability, error-reporting, lane-equalization, margining, CCIX/ESM, and high-speed link field definitions. It then crosses the generated address-block marker for `nbio_pcie1_bifplr5_cfgdecp` and begins the `BIFPLR5_0` bridge configuration field set through the first visible `SLOT_STATUS` masks. The chunk ends before the rest of `BIFPLR5_0_SLOT_STATUS` is visible.

The chunk has 2,163 `#define` lines and 255 register/comment marker lines. Its API value is compile-time bit layout: it does not define register offsets, base addresses, or access functions.

## APIs And Data Defined

- The public API surface is macro names following the generated pattern `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Visible macros define bit positions and bit masks for 16-bit and 32-bit PCIe configuration registers. Masks use an `L` suffix, such as `0x0001L`, `0x00FFL`, `0x000F0000L`, and `0xFFFFFFFFL`.
- Register addresses are not defined here. Consumers need the matching NBIO 7.7.0 offset/base headers to combine these field masks with actual MMIO or configuration-space addresses.
- The `BIFPLR4_1` portion includes PCIe capability-list fields, MSI-map capability fields, vendor-specific enhanced capability fields, virtual-channel capability/control/status fields, device serial number fields, advanced error reporting fields, secondary PCIe capability fields, ACS/multicast capability fields, L1 PM substate fields, DPC and RP PIO fields, ESM fields, data-link feature fields, 16GT/32GT link fields, margining fields, and CCIX fields.
- Repeated lane groups are exposed for lanes 0 through 15. These include `PCIE_LANE_*_EQUALIZATION_CNTL`, `LANE_*_EQUALIZATION_CNTL_16GT`, `LANE_*_MARGINING_LANE_CNTL`, `LANE_*_MARGINING_LANE_STATUS`, and ESM lane equalization control groups for 20GT and 25GT.
- The `BIFPLR5_0` portion starts a new address block and defines standard PCI/PCIe bridge configuration fields: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, bus numbers, I/O and memory windows, ROM base, interrupts, bridge controls, vendor/adapter/PMI capability fields, PCIe device/link/slot capability and control/status fields.

Major visible register families:

- PCIe capability list headers: `*_ENH_CAP_LIST`, `*_CAP_LIST`, `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Configuration identity and bridge fields: vendor/device IDs, command/status, class code, bus numbers, memory and prefetchable memory windows, I/O base/limit, interrupt line/pin, and bridge control fields.
- Virtual channel fields: port VC capability/control/status and VC0/VC1 resource capability/control/status fields.
- Error handling fields: AER uncorrectable/correctable status, mask, severity, header logs, root error command/status, error source ID, DPC control/status/source, and RP PIO status/mask/severity/sys-error/exception/log fields.
- Link training and high-speed capability fields: standard link cap/control/status, link control 3, lane error status, 16GT and 32GT link capability/control/status, lane equalization presets and coefficients.
- Power-management and reliability fields: L1 PM substate capability/control fields, data-link feature fields, ESM capability/status/control fields, and CCIX ESM fields.
- Margining and lane diagnostics: margining port capability/status and per-lane margining control/status fields.

## Control Flow

There is no runtime control flow in this chunk. The header contributes tokens used by other driver code at compile time.

Typical consuming flow:

1. AMDGPU/NBIO code includes this shift/mask header with the matching NBIO 7.7.0 offset header.
2. A register helper reads or writes a PCIe/NBIO register selected by an offset macro from another generated header.
3. The helper uses the `__SHIFT` and `_MASK` macros to pack a field into a register value or extract a field from a read value.
4. Hardware behavior changes only when the consumer performs the register read/write; this header itself does not execute.

The macros can still influence driver control indirectly. Polling loops, interrupt handlers, error recovery, link retraining, equalization, margining, and DPC flows may branch based on field values extracted with these masks.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to interpret or modify hardware state in the `BIFPLR4_1` and `BIFPLR5_0` PCIe bridge configuration register spaces.
- `BIFPLR4_1` state represented here includes MSI mapping enable/fixed/type fields, virtual-channel mapping and arbitration, serial-number words, AER status/mask/severity/logging, root error command/status, ACS controls, multicast controls and address masks, L1 PM substate timing and enable bits, DPC controls/status/source IDs, RP PIO error classification and logs, ESM status/control/capability fields, data-link feature exchange, PCIe 16GT/32GT link controls, CCIX capability/control, and lane equalization or margining state.
- `BIFPLR5_0` state represented here includes PCI command enables, bridge status bits, class and header identity fields, bus-number routing, I/O and memory aperture configuration, interrupt routing, bridge control bits, power-management capability/status/control bits, PCIe device error enables/status, link capability/control/status, slot capability/control, and the beginning of slot status.
- Several groups represent status or log registers rather than ordinary writable configuration fields. Consumers must rely on register semantics outside this chunk to know whether fields are read-only, write-one-to-clear, sticky, or sequence-sensitive.

## Dependencies

- This file depends only on the C preprocessor in this slice; it has no local include statements or type dependencies in the requested range.
- Address-level access depends on the matching generated NBIO 7.7.0 offset/base definitions, expected elsewhere under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`.
- Driver use depends on AMDGPU register helper macros and code that paste register/field tokens into `__SHIFT` and `_MASK` names.
- Semantic correctness depends on the ASIC register database or generator that produced `nbio_7_7_0_sh_mask.h`. This chunk exposes names and bit positions, but not field access permissions or reset values.
- The visible `// addressBlock: nbio_pcie1_bifplr5_cfgdecp` marker is a generated boundary cue. The `BIFPLR5_0` macros after it are a different address block from the preceding `BIFPLR4_1` macros.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can compile cleanly while selecting the wrong PCIe field.
- The file is highly repetitive. Lane-indexed groups for lanes 0-15 and repeated status/mask/severity register shapes are vulnerable to generator or copy-propagation mistakes that are hard to detect by type checking.
- Several field names include repeated words because the register name and field name both contain terms like `MASK`, `STATUS`, or `SEVERITY`, for example `BIFPLR4_1_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Consumers should treat these as generated API names rather than simplify them manually.
- Status, mask, severity, clear, and log registers use similar field names with different hardware semantics. Mixing AER status with mask/severity fields, or RP PIO status with mask/severity/sys-error/exception fields, could hide errors or misclassify faults.
- Link, lane equalization, and margining fields often encode multi-bit presets, coefficients, lane numbers, or timing values. Incorrect packing could degrade link training or cause false link-status interpretation.
- Some masks cover high bits such as `0xFFF00000L`, `0xFF000000L`, or full-word fields. Consumers must preserve unrelated and reserved bits unless the hardware programming sequence explicitly owns the whole register.
- The chunk crosses from `BIFPLR4_1` into `BIFPLR5_0`. Any automated grouping, documentation merge, or token search should avoid treating these as one continuous register instance.

## Unresolved Cross-Chunk References

- Lines before 97060 contain the start of `BIFPLR4_1_SSID_CAP`; this chunk begins with only `SUBSYSTEM_ID__SHIFT` and the visible subsystem masks, so the earlier field shift definitions are outside this report.
- Lines after 99479 contain the rest of `BIFPLR5_0_SLOT_STATUS`, including additional slot status masks after `MRL_SENSOR_CHANGED_MASK`.
- Register offsets, base addresses, reset values, and access permissions are outside this chunk. They must be resolved from companion generated headers and hardware documentation.
- Consumer code paths are outside this generated header, so this chunk alone cannot identify which fields are actively used by Linux AMDGPU, which are reserved for firmware tables, or which are only exposed for completeness.
- Field semantics are inferred from generated names. Authoritative behavior for write-one-to-clear, read-only, sticky error logs, interrupt enable bits, and side-effecting controls remains a cross-chunk or external-documentation dependency.
