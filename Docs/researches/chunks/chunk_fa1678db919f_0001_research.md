# Chunk Research: chunk_fa1678db919f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 1-2435

## Scope And Role

This chunk is the opening slice of the AMDGPU NBIO 7.4 register shift/mask header. It is declarative C preprocessor data only: it exports `#define` constants for hardware register bit positions and masks, with no functions, structs, variables, loops, or runtime statements.

The visible source starts with the MIT-style AMD copyright/license block and the include guard `_nbio_7_4_SH_MASK_HEADER`, then defines field metadata for two NBIO address blocks:

- `nbio_pcie0_pswuscfg0_cfgdecp`, mostly exposed through `PSWUSCFG0_*` and some unprefixed PCIe capability macros.
- The beginning of `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, exposed through `BIF_CFG_DEV0_EPF0_0_*` macros.

The chunk ends inside the `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2` register family, so the final register group is incomplete in this chunk.

## APIs And Exports

The exported API surface is a large set of preprocessor constants with a consistent naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the zero-based bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as an integer literal, generally suffixed with `L`.
- Comment lines such as `//PSWUSCFG0_COMMAND` and `// addressBlock: ...` group the constants by register and register block.

Major `PSWUSCFG0_*` macro families visible in this chunk include:

- Conventional PCI/PCIe config header fields: vendor/device IDs, command/status bits, revision/class fields, cache line, latency, header type, BIST, bridge bus numbering, I/O and memory window base/limit fields, interrupt line/pin, and bridge control.
- Power management capability fields: `PSWUSCFG0_PMI_CAP_LIST`, `PSWUSCFG0_PMI_CAP`, and `PSWUSCFG0_PMI_STATUS_CNTL`.
- PCI Express capability fields: `PSWUSCFG0_PCIE_CAP_LIST`, `PSWUSCFG0_PCIE_CAP`, device capability/control/status, link capability/control/status, and second-generation capability/control/status registers.
- MSI and subsystem capability fields: MSI message control/address/data, SSID capability, and MSI map capability/address fields.
- PCIe extended capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, LTR, ARI, L1 PM substate, Enhanced Speed Mode, Data Link Feature, 16 GT/s PHY, and lane margining capability groups.
- Lane-indexed repeated definitions for lanes 0 through 15:
  - `PSWUSCFG0_PCIE_LANE_<n>_EQUALIZATION_CNTL`
  - `PSWUSCFG0_LANE_<n>_EQUALIZATION_CNTL_16GT`
  - `PSWUSCFG0_LANE_<n>_MARGINING_LANE_CNTL`
  - `PSWUSCFG0_LANE_<n>_MARGINING_LANE_STATUS`

The `BIF_CFG_DEV0_EPF0_0_*` portion begins at line 2082 and mirrors many PCIe endpoint-function config-space concepts:

- IDs and basic config header fields: vendor/device ID, command/status, revision/class, BIST, BAR1 through BAR6, subsystem adapter ID, ROM BAR, capability pointer, interrupts, min grant, and max latency.
- Vendor and power-management capability fields.
- PCIe capability fields through device/link capability and control/status fields.
- `BIF_CFG_DEV0_EPF0_0_DEVICE_CAP2` is complete in this range.
- `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2` starts at line 2432, but only the first three shift macros are included by the requested line range.

There are no callable C APIs. Consumers include this header to compose register reads/writes, field extraction, and field insertion expressions alongside the companion offset header.

## Control Flow

There is no runtime control flow. The only control structure in this chunk is the include guard:

- `#ifndef _nbio_7_4_SH_MASK_HEADER`
- `#define _nbio_7_4_SH_MASK_HEADER`

The closing `#endif` is outside this chunk. Within the visible lines, every macro after the guard is unconditional. Build-time selection occurs only by whether a translation unit includes this file and which symbols from it are referenced.

Field-use control flow exists in downstream code rather than here. Typical downstream patterns are expected to read a register address from `nbio_7_4_offset.h`, mask with a `*_MASK`, and shift by the matching `*_SHIFT`; this chunk supplies only the constants.

## State

This chunk declares no storage and maintains no mutable state.

The represented hardware state is external to the header:

- Command/control macros describe writable hardware state, such as memory access enable, bus mastering, interrupt disable, PME enable/status, link retraining, ACS controls, LTR enable, and lane margining controls.
- Status/capability macros describe read-only or status-oriented hardware state, such as PCIe errors, link width/speed, equalization completion, lane error bits, margining status, and capability-list metadata.
- Many masks span 16-bit or 32-bit registers; consumers must preserve unrelated bits when modifying fields.

## Dependencies

Direct dependencies visible from the file organization:

- The include guard prevents duplicate inclusion of this header in one translation unit.
- The mask constants are paired with register-address constants in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`, for example `cfgPSWUSCFG0_*` offsets corresponding to the `PSWUSCFG0_*` masks in this chunk.
- The macro names are consumed by AMDGPU NBIO/power-management code that includes `nbio_7_4_sh_mask.h`, including `amdgpu/nbio_v7_4.c` and several SMU/powerplay files.

Semantic dependencies:

- Correct usage depends on matching each `*_MASK` with its sibling `*_SHIFT` and with the correct register address from the offset header.
- The constants encode AMD NBIO 7.4 hardware layout; they depend on generated ASIC register metadata rather than local C logic.
- PCIe capability groups assume PCI/PCIe config-space semantics: capability IDs/versions/next pointers, standard command/status behavior, AER error masks/status/severity, ACS, ARI, LTR, L1 substates, and lane equalization/margining.

## Risks And Edge Cases

- The line range ends mid-register at `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2__ARI_FORWARDING_EN__SHIFT`. The matching remaining shift macros and all masks for this register are outside the requested chunk; any merged report must join the next chunk before evaluating that register family.
- Because this is a generated-style header, hand-editing individual masks or shifts is high risk. A one-bit error can silently corrupt MMIO/config-space field extraction or writes.
- Some macros describe write-sensitive hardware control bits, including link disable/retrain, FLR/initiate reset, ACS routing, PME status, ECRC controls, emergency power reduction, and lane margining. Downstream code must preserve unrelated bits and respect hardware sequencing.
- Several repeated lane families rely on uniform per-lane patterns. Copy/paste or generation errors would likely affect only one lane and can be hard to diagnose without lane-specific hardware tests.
- The suffix `L` leaves literal width dependent on the C ABI, but the masks are at most 32 bits in this chunk. Consumers should still use unsigned/register-width types to avoid sign-extension surprises around masks such as `0x80000000L` on ABIs where `long` is 32-bit signed.
- The file appears to contain later repeated address-block material for the same or similar `BIF_CFG_DEV0_EPF0_0_*` macro names outside this chunk. Whole-file analysis must check whether later definitions are identical redefinitions or generated block duplicates and whether the compiler tolerates them without diagnostics.
- The opening include guard is not closed within this chunk. The chunk alone is not a syntactically complete header.

## Unresolved Cross-Chunk References

- The rest of `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2` begins at line 2436 and must provide the remaining shifts and masks for atomic operations, IDO, LTR, emergency power reduction, ten-bit tags, OBFF, and TLP prefix blocking.
- The rest of the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block continues after this chunk with later endpoint PCIe capability, AER, and extended capability fields.
- The closing `#endif` for `_nbio_7_4_SH_MASK_HEADER` is outside this range.
- Later address blocks in the same file, including EPF1, VF blocks, RCC, GDC, RAS, and PCIe directory blocks, are outside this chunk and are required for whole-file coverage.
- Whole-file dependency mapping needs both later chunks of this mask header and `nbio_7_4_offset.h` to confirm every mask family has a corresponding address macro.
