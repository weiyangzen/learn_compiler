# Chunk Research: chunk_054a4bb1bd8d_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 24698-27129

## Scope

This chunk is part of an AMD NBIO 7.11.0 ASIC register shift/mask header. It contains only C preprocessor definitions and register-section comments; there are no functions, structs, enums, storage definitions, or executable statements.

The range starts in the middle of `BIF_CFG_DEV0_RC0_COMMAND` mask definitions and continues through the bulk of the root-complex `BIF_CFG_DEV0_RC0_*` PCI/PCIe configuration space fields. At line 26304 it switches to the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block and begins endpoint-function `BIF_CFG_DEV0_EPF0_0_*` PCI/PCIe configuration field definitions. The chunk ends after `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CAP` and before the matching `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CNTL` block.

## APIs And Exposed Interface

The public interface in this chunk is a large set of `#define` constants using the generated AMD register naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit shift position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask for that field.

Within the requested line range there are 2147 `#define` entries: 1069 shift constants and 1078 mask constants. The masks use integer literals with an `L` suffix and are intended for bit extraction and update code elsewhere in the driver, commonly through macros such as `(value & FIELD_MASK) >> FIELD_SHIFT` or read-modify-write helpers.

Major root-complex macro families visible here include:

- PCI header and bridge configuration for `BIF_CFG_DEV0_RC0_*`: command/status, revision/class, cache line, latency, header/BIST, BARs, bus numbering, I/O and memory base/limit windows, ROM, interrupt line/pin, bridge control, and capability pointers.
- Power management capability: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`.
- PCIe capability: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root capability/control/status, and second-generation `*_CAP2`, `*_CNTL2`, and `*_STATUS2` blocks.
- MSI and subsystem/vendor-specific capability blocks.
- PCIe enhanced capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, access control services, data link feature, 16 GT/s PHY, margining, and router timing data.
- Repeated per-lane fields for lanes 0-15 covering PCIe equalization, 16 GT/s equalization, and margining control/status.

Major endpoint-function macro families visible here include:

- PCI endpoint identity/header fields for `BIF_CFG_DEV0_EPF0_0_*`: vendor/device ID, command/status, revision/class, BAR1-BAR6, adapter ID, ROM, capability pointer, interrupts, min grant, max latency, and vendor capability data.
- Endpoint power management and PCIe capability fields mirroring the root-complex definitions where applicable: PM capability/status, PCIe device/link capabilities, controls, statuses, and `*_CAP2`/`*_CNTL2`/`*_STATUS2` fields.
- Endpoint MSI/MSI-X fields, including MSI address/data, mask, pending bits, MSI-X table, and pending bit array descriptors.
- Endpoint PCIe enhanced capabilities for vendor-specific data, virtual channels, device serial number, advanced error reporting, header/TLP prefix logging, and the start of enhanced BAR sizing/control data.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: comment markers group subsequent shift/mask macros by register. Consumers impose runtime behavior by including this header and using the constants in register access code.

The generated pattern is consistent:

1. A comment names a register block, such as `//BIF_CFG_DEV0_RC0_LINK_CNTL`.
2. All `__SHIFT` constants for fields in that register are listed.
3. All matching `_MASK` constants for the same fields are listed.
4. The next comment starts the next register block.

The exception is the chunk boundary: line 24698 begins after the `BIF_CFG_DEV0_RC0_COMMAND` shifts and first mask, and line 27129 ends before the `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CNTL` definitions.

## State And Data Model

This header models hardware register state as bitfield metadata. It does not store state itself. The represented state includes:

- PCI command/status bits for access enablement, bus mastering, interrupt disable, capability-list presence, target/master abort indications, and system error reporting.
- PCI bridge windows and bus topology state for root-complex configuration: primary/secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable memory windows, and bridge control bits.
- PCIe device/link capability and control state: payload sizes, phantom functions, extended tags, L0s/L1 latency, link speed/width, ASPM, read completion boundary, link disable/retrain, common clock, bandwidth management, and autonomous bandwidth interrupt bits.
- Slot and root-port state for attention/power indicators, hot-plug control, presence detect, power fault, command completion, PME, CRS visibility, and error-message enable/status fields.
- Advanced error reporting state: uncorrectable/correctable error status, mask, severity, ECRC capability/enables, first error pointer, TLP header logs, TLP prefix logs, root error command/status, and error source IDs.
- Per-lane equalization and margining state for lanes 0-15, including downstream/upstream presets, coefficients, lane errors, receiver number, timing/voltage steps, error counters, sampling reporting, and margining readiness.
- Endpoint BAR and interrupt-related state, including MSI/MSI-X capability, message address/data, mask/pending bits, MSI-X table and PBA descriptors, and early enhanced BAR sizing fields.

The root-complex and endpoint-function groups are parallel but not identical. For example, the root-complex section includes slot/root-port and bridge-window fields, while the endpoint-function section includes six endpoint BARs, MSI-X fields, and adapter/vendor-capability fields.

## Dependencies

This chunk has no local includes or direct code dependencies. Its practical dependencies are external:

- It must be included by C sources or other generated headers that know the corresponding NBIO register offsets.
- Correct use depends on matching register-address definitions, likely in a companion `*_d.h` or similarly generated ASIC register header.
- The constants encode AMD NBIO 7.11.0 hardware layout and must stay synchronized with the register specification and any generated headers for the same IP version.
- Consumers need the standard AMDGPU register access helpers or equivalent bitfield helpers to read/write the hardware registers that these masks describe.

## Risks

- Because these are generated bitfield constants, a single incorrect shift or mask silently misprograms hardware. Errors would typically appear as PCIe capability misreporting, failed link training, bad power-management behavior, broken interrupt delivery, or incorrect AER handling.
- The repeated per-lane blocks are mechanically similar and easy to copy or generate incorrectly. Lane index mismatches would target the wrong equalization or margining field.
- Some field names intentionally contain `MASK` as part of the field name, producing identifiers like `..._ERR_MASK__DLP_ERR_MASK_MASK`. These are valid but easy for humans and simple scripts to misread.
- Boundary-local interpretation is incomplete. The first register in this chunk is missing its preceding shifts and one mask, and the final BAR2 capability is missing the subsequent BAR2 control block.
- The `L` suffix type can matter in expressions on platforms where `long` width differs. In kernel builds this pattern is common, but consumers should avoid assumptions beyond the intended register width.

## Unresolved Cross-Chunk References

- Lines before 24698 contain the `BIF_CFG_DEV0_RC0_COMMAND` comment, all of its `__SHIFT` definitions, and `BIF_CFG_DEV0_RC0_COMMAND__IOEN_DN_MASK`. This chunk only contains the remaining command masks.
- Companion register address definitions are not present in this `*_sh_mask.h` slice. Any analysis of actual offsets or register access sites requires adjacent generated address headers and driver C files.
- Lines after 27129 continue `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CNTL` and likely subsequent BAR capability/control blocks. This chunk only establishes `BAR2_CAP__BAR_SIZE_SUPPORTED`.
- Runtime semantics such as read-only, write-one-to-clear, reset values, and side effects are not encoded in the visible macros. Those require the hardware register specification or driver access patterns in other chunks.
