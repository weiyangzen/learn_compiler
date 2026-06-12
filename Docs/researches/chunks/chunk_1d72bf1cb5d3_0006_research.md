# Chunk Research: chunk_1d72bf1cb5d3_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 12322-14805

## Scope

This chunk is part of the AMD NBIO 7.2.0 generated register shift/mask header. It contains only C preprocessor constants and register-section comments; there are no functions, structs, enums, storage definitions, includes, or executable statements.

The range starts in the middle of the endpoint-function 5 power-management status/control register, `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL`, containing only the final mask constants for that register. It then continues through the remaining `BIF_CFG_DEV0_EPF5_*` PCIe endpoint-function capability blocks, including MSI/MSI-X, vendor-specific enhanced capability, AER, enhanced BAR control, power budget, DPA, ACS, PASID, ARI, TPH requester control, and TPH steering table entries 0-63.

At line 13459 the chunk switches to `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` and defines the corresponding `BIF_CFG_DEV0_EPF6_*` endpoint-function configuration fields from vendor/device ID through TPH steering table entries 0-63.

At line 14775 it switches again to `// addressBlock: nbio_pcie0_bifplr0_cfgdecp`, begins the `BIFPLR0_*` PCIe/PCI bridge-like configuration namespace, and defines `VENDOR_ID`, `DEVICE_ID`, and `COMMAND` fields. The range ends on the `//BIFPLR0_STATUS` comment before the status field definitions.

## APIs And Exposed Interface

The exposed interface is a generated set of `#define` constants. The naming convention is consistent with other AMD ASIC register headers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field inside a hardware register.
- `<REGISTER>__<FIELD>_MASK` gives the corresponding unshifted bit mask.

Within this line range there are 2127 `#define` entries: 1061 shift constants and 1066 mask constants across 351 register-name groups. The imbalance is caused by the chunk starting in the middle of `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL`, where only trailing masks are present inside this chunk.

Major macro families visible in this chunk include:

- `BIF_CFG_DEV0_EPF5_*`: endpoint-function 5 PCIe capability and enhanced capability metadata, starting with the tail of power-management status/control and continuing through TPH steering table entry 63.
- `BIF_CFG_DEV0_EPF6_*`: endpoint-function 6 PCI header, power management, PCIe device/link capability, MSI/MSI-X, vendor-specific, AER, enhanced BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester/steering-table metadata.
- `BIFPLR0_*`: the beginning of a separate `nbio_pcie0_bifplr0_cfgdecp` address block, with vendor/device ID and command-register field masks/shifts.

The PCI/PCIe semantic areas represented are broad:

- PCI identity/header fields: vendor ID, device ID, command, status, revision ID, class code fields, cache line, latency, header type, BIST, BARs, ROM base, capability pointer, interrupts, min grant, max latency, adapter ID, and vendor capability entries.
- Power management capability fields: capability IDs and pointers, version/support bits, current power state, PME enable/status, data select/scale, and power data.
- PCIe capability fields: device capabilities/control/status, link capabilities/control/status, and PCIe capability 2/link capability 2/control 2/status 2 fields.
- Interrupt capability fields: MSI and MSI-X capability list, message control, message address/data, mask/pending data, MSI-X table, and pending bit array descriptors.
- PCIe enhanced capabilities: vendor-specific, AER, enhanced BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester/steering tables.

The constants are intended to be consumed by register-access and bitfield helper code elsewhere in the driver, typically with companion address definitions from generated `*_d.h` style headers.

## Control Flow

There is no runtime control flow in this chunk. The only sequence is textual grouping:

1. A comment names a hardware register or address block.
2. The register's `__SHIFT` constants are emitted first.
3. The register's `_MASK` constants follow.
4. The next comment starts a new register group.

The main visible boundary transitions are:

- Lines 12322-13452: tail of `BIF_CFG_DEV0_EPF5_*`.
- Lines 13459-14768: `BIF_CFG_DEV0_EPF6_*`.
- Lines 14775-14805: start of `BIFPLR0_*`.

Any runtime behavior is imposed by C files that include this header and use these constants when reading, composing, masking, or writing MMIO/PCI configuration values.

## State And Data Model

This header does not store state. It describes how external hardware state is packed into register bitfields.

The `BIF_CFG_DEV0_EPF5_*` and `BIF_CFG_DEV0_EPF6_*` groups model endpoint PCIe configuration state, including:

- Device identity and PCI command/status state, such as access enablement, bus mastering, parity/SERR response, interrupt disable, capability-list presence, abort/error reporting, and DEVSEL timing.
- BAR sizing/control state for BAR1-BAR6 through enhanced BAR capability/control fields, with support for BAR sizing availability, sizing disables, current BAR size, resize commands, and BAR index selection.
- Device/link capability and negotiated link state, such as payload size, read request size, relaxed ordering, no snoop, FLR, completion timeout, atomic operation support, LTR/OBFF/TPH support, link speed/width, ASPM, retraining, common clock, bandwidth notification, and equalization-related status bits.
- Power-management and dynamic power-allocation state, including D-states, PME, power budgeting, DPA capability, substate power allocation entries 0-7, latency indicator, status, and control.
- Interrupt-delivery state for MSI and MSI-X, including 32-bit and 64-bit message address/data paths, masks, pending bits, MSI-X table offset/BIR, and PBA offset/BIR.
- Error-reporting state through AER uncorrectable error status/mask/severity, correctable error status/mask, ECRC capability/enables, first error pointer, header logs, and TLP prefix logs.
- Access/security/virtualization-adjacent PCIe capabilities, including ACS source validation, translation blocking, P2P request/completion redirect/upstream forwarding/egress control/direct translation, PASID width and enable bits, ARI next-function and function-group fields, and TPH requester/st-table mode fields.
- TPH steering table entries 0-63 for both EPF5 and EPF6, where each table register exposes lower and upper 8-bit steering entries.

The `BIFPLR0_*` tail of the chunk begins modeling a separate PCIe block's configuration state:

- `BIFPLR0_VENDOR_ID` and `BIFPLR0_DEVICE_ID` each expose one 16-bit field.
- `BIFPLR0_COMMAND` exposes standard PCI command bits such as I/O access, memory access, bus mastering, special cycles, memory write invalidate, PAL snoop, parity response, SERR enable, fast back-to-back enable, and interrupt disable.
- `BIFPLR0_STATUS` is named by the final comment, but its field constants are outside this chunk.

## Dependencies

This chunk has no direct textual dependencies such as `#include` lines. Its practical dependencies are external and generated:

- Register address/offset definitions are required from companion generated headers for `nbio_7_2_0`; this file only provides masks and shifts.
- Correct use depends on AMDGPU register access helpers or equivalent kernel code that knows whether a field is read-only, write-one-to-clear, write-preserve, or has side effects.
- The field layout must remain synchronized with the NBIO 7.2.0 hardware specification and with the source generator that emitted both address and shift/mask headers.
- Consumers must use the correct namespace for the targeted function/block. EPF5, EPF6, and BIFPLR0 fields are similar in many places but are not interchangeable symbols.

## Risks

- Bitfield constants are hardware contracts. A wrong shift or mask can silently misprogram PCIe configuration, causing link negotiation issues, interrupt delivery failures, broken power management, incorrect BAR sizing, or incorrect AER reporting.
- EPF5 and EPF6 are highly repetitive. Mechanical generation errors, copy/paste mistakes, or script-level grouping mistakes would be hard to spot by review because many blocks differ only by endpoint-function number.
- The 64-entry TPH steering tables are especially repetitive. An index mismatch would compile normally but could address the wrong steering table slot.
- Some field names include words like `MASK` as part of the hardware field name, and the generated macro suffix adds another `_MASK`, producing identifiers that can be confusing to simple parsers or manual readers.
- The chunk begins and ends on incomplete register groups. Treating this slice as a complete API surface would omit part of `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` and all of the `BIFPLR0_STATUS` field definitions.
- The constants use `L`-suffixed integer literals. This is conventional in these generated headers, but consumers should keep expressions in appropriate unsigned register-width types to avoid sign/width surprises when composing 32-bit masks.

## Unresolved Cross-Chunk References

- Lines before 12322 contain the `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` comment, all of its shift constants, and earlier masks such as `POWER_STATE`, `NO_SOFT_RESET`, `PME_EN`, and `DATA_SELECT`. This chunk starts only with `DATA_SCALE_MASK` and later masks.
- Earlier chunks also contain the beginning of the EPF5 address block, including EPF5 vendor/device/header fields and power-management capability definitions before the status/control tail.
- Lines after 14805 contain the actual `BIFPLR0_STATUS__*` shift and mask definitions and likely continue the rest of the `BIFPLR0_*` configuration-space field map.
- Actual register offsets, reset values, access permissions, and side effects are not present in this `*_sh_mask.h` slice. They require companion address headers, generated register documentation, and the driver access sites that include these macros.
- Runtime use sites are not visible here, so no conclusion can be made from this chunk alone about which EPF5/EPF6/BIFPLR0 fields are programmed by the AMDGPU driver versus merely exposed by generated headers.
