# Chunk Research: chunk_3f89dee318e4_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 74081-76498

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for bit positions and bit masks in PCI/PCIe configuration-space registers under `BIF_CFG_DEV0_EPF0_*` virtual-function address blocks.

The range is data-only. It has no structs, enums, functions, inline helpers, or executable statements. It starts inside the `BIF_CFG_DEV0_EPF0_VF9_1_PCIE_UNCORR_ERR_STATUS` mask definitions, covers the tail of VF9 advanced-error-reporting fields, complete repeated field maps for VF10, VF11, and VF12, then begins VF13 and ends inside the `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` mask definitions.

Visible address-block markers in this chunk are:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- `__SHIFT` constants define the low bit position of a register field. `*_MASK` constants define the field mask in the register's native width.
- This chunk contains 2,140 visible `#define` directives. By prefix, there are 184 VF9 macros, 638 VF10 macros, 638 VF11 macros, 638 VF12 macros, and 42 VF13 macros.
- VF10, VF11, and VF12 expose the same repeated PCI configuration register field layout. The repetition is intentional and represents separate virtual-function register blocks, not duplicate API declarations.

Major visible register families include:

- PCI config header fields: vendor/device ID, command, status, revision/programming interface/subclass/base class, cache line, latency, header/BIST, BARs 1-6, CardBus CIS pointer, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability-list headers, device capability/control/status, link capability/control/status, second-generation device and link capability/control/status registers.
- MSI/MSI-X fields: MSI capability header and message control, message address/data/mask/pending registers including 64-bit variants, MSI-X capability/header, table BIR/offset, and PBA BIR/offset.
- Vendor-specific PCIe extended capability fields: extended capability list header, VSEC header, and two full-width scratch registers.
- Advanced Error Reporting fields: AER extended capability header, uncorrectable error status/mask/severity bits, correctable error status/mask bits, AER capability/control, header logs 0-3, and TLP prefix logs 0-3.
- ARI and RTR fields: ARI extended capability list, ARI capability/control fields, RTR extended capability list, and reset/DL-up/FLR/D3hot-to-D0 timing data.

## Control Flow

There is no runtime control flow in this chunk. The constants are consumed through macro expansion by driver code that reads, writes, masks, or updates NBIO registers.

The typical consuming flow is:

1. A source file includes `nbio_4_3_0_offset.h` for register addresses and `nbio_4_3_0_sh_mask.h` for field positions.
2. Register helper macros paste or reference a register-field name to obtain the `__SHIFT` and `*_MASK` constants.
3. Consumers extract fields with `(value & MASK) >> SHIFT` or compose writes by shifting a field value and applying the mask.
4. The paired offset header supplies the register location; this header supplies only the bitfield layout.

Incorrect values here can change control flow indirectly by making later driver branches observe the wrong PCIe state, configure the wrong capability bits, fail to mask an interrupt/error source, or write a field into the wrong bit position.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- The constants describe hardware-visible state in NBIO virtual-function PCI/PCIe configuration blocks.
- Consumer reads can interpret PCI command/status bits, PCIe device/link capability and status, MSI/MSI-X state, AER error status, ARI controls, and readiness timing fields using these masks.
- Consumer writes can alter hardware state when using the masks for command bits, PCIe device/link controls, MSI/MSI-X enable/mask fields, AER masks/severity/control fields, ARI controls, or RTR timing-valid fields.
- The repeated VF10/VF11/VF12 field layout means state is instance-specific even when field names and bit positions are identical. A correct field mask still affects the wrong virtual function if paired with the wrong offset macro from the companion offset header.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- The companion address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; it defines where these register fields live.
- Related generated defaults live in NBIO default headers such as `nbio_6_1_default.h`, which show the same style of per-VF PCI config register defaults for neighboring NBIO generations.
- Runtime access depends on AMDGPU register helpers and NBIO/SMU code paths that combine offsets, masks, and shifts for MMIO or indirect PCIe configuration-space operations.
- PCIe semantic dependencies are external to this header: the field names mirror PCI/PCIe capability, MSI/MSI-X, Advanced Error Reporting, ARI, and readiness-time-reporting definitions.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed mask or shift can compile cleanly while extracting or modifying the wrong hardware bits.
- Shift/mask pairs must remain consistent. For single-bit fields, `MASK` should equal `1 << SHIFT`; for multi-bit fields, the mask width and low bit must match the documented field.
- Token-pasting and generated-register users depend on exact macro spelling, including the VF instance number, `_1_` segment, register name, field name, and `__SHIFT`/`_MASK` suffix conventions.
- Repeated VF blocks are intentionally near-identical. Manual edits risk introducing a one-instance-only mismatch that is hard to detect by normal compilation.
- The chunk begins mid-register group. The missing preceding VF9 `PCIE_UNCORR_ERR_STATUS` shift definitions and first mask line are not local errors.
- The chunk ends mid-register group. The rest of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` and later VF13 register fields are outside this range.
- Some masks are full-width (`0xFFFFFFFFL`) or 16-bit/8-bit values depending on the PCI config register width. Width changes are part of the ABI with hardware and should not be normalized mechanically.
- Because this is generated hardware-description content, regeneration from the authoritative register database is safer than hand-editing individual constants.

## Unresolved Cross-Chunk References

- Lines before 74081 contain the start of VF9 `PCIE_UNCORR_ERR_STATUS`, including earlier shifts and at least the first mask definition for that register.
- Lines after 76498 contain the remainder of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS`, subsequent VF13 PCI config registers, and later generated blocks in the same include guard.
- The companion `nbio_4_3_0_offset.h` is required to map these field definitions to concrete register addresses.
- The default/reset values for these registers are outside this chunk and may live in separate generated NBIO default headers.
- Runtime behavior is outside this header in NBIO, SMU, PCIe error-handling, interrupt, and register-helper code. This chunk only supplies field constants to those paths.
- The hardware register generator or source database that explains exact per-field availability, reserved bits, and VF block ordering is not visible in this source range.
