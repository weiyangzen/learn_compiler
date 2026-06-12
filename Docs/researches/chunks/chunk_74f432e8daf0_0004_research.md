# Chunk Research: chunk_74f432e8daf0_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 7583-10033

## Scope

This chunk is part of a generated AMD NBIO register shift/mask header. It exposes C preprocessor constants for bit positions and masks, not callable functions or runtime data structures. The chunk begins inside the `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI` register definition, covers the tail of the VF15 GFX MSI-X table, then covers most of the `PSWUSCFG0_0` PCIe upstream-switch configuration block and the beginning-to-mid portion of the `BIF_CFG_DEV0_RC0` root-complex configuration block.

The visible address blocks are:

- `nbio_pcie0_pswuscfg0_cfgdecp`, starting at line 7621.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, starting at line 9321.

## APIs And Exports

The public surface is a large set of `#define` constants following the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask value, usually with an `L` suffix.

Important register families visible in this chunk:

- `RCC_DEV0_EPF0_VF15_GFXMSIX_*`: MSI-X vector register field masks for VF15, including vector address high/low, message data, vector mask bit, and pending-bit array fields.
- `PSWUSCFG0_0_*`: PCI-compatible and PCIe capability/config-space field masks for an upstream-switch configuration endpoint. This includes vendor/device IDs, command/status, bus ranges, memory/prefetchable windows, MSI, PM, PCIe capabilities, AER, VC, ACS, multicast, LTR, ARI, DLF, 16 GT/s PHY, lane equalization, lane margining, and 32 GT/s PHY fields.
- `BIF_CFG_DEV0_RC0_*`: root-complex PCI/PCIe config-space field masks. The chunk includes conventional PCI header fields, PM/PCIe capabilities, link/device/slot capabilities and controls, MSI fields including extended message data, SSID, vendor-specific enhanced capability, VC capability/resource fields, and the first macro for device serial number enhanced capability.

There are no inline helper macros, function-like macros, typedefs, enums, structs, or exported symbols in this chunk. Consumers are expected to combine these mask/shift constants with offset definitions from the paired `nbio_4_3_0_offset.h` header and with register access helpers elsewhere in the AMDGPU driver.

## Control Flow

There is no executable control flow. The file is compile-time data for register field extraction and construction.

The logical flow of the chunk is register-table ordering:

1. Finish a previous MSI-X VF15 register table. The first line in range is only the mask part of `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI`; its shift macro and preceding vector register context are outside the chunk.
2. Define complete VF15 MSI-X vector 1 message data/control, vectors 2 and 3, and the pending-bit array.
3. Enter `PSWUSCFG0_0` and enumerate config-space fields in PCI capability order, moving from basic header fields through PCIe capabilities, advanced error reporting, secondary PCIe capabilities, lane equalization and margining, and 32 GT/s capability support.
4. Enter `BIF_CFG_DEV0_RC0` and start a similar root-complex config-space register map, including bridge/root-port fields such as slot capability/control/status that do not appear in the same way in the upstream-switch block.
5. End inside `BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`; only its `CAP_ID` shift macro is included in this chunk, while the rest of that register continues in the next chunk.

## State And Data Semantics

The constants encode hardware register state layout:

- Address/data fields are often full-width masks such as `0xFFFFFFFFL`; low-address fields for MSI/MSI-X use a shift of `0x2` and masks ending in `...FFFCL`, reflecting alignment.
- Boolean controls and statuses use one-bit masks, such as MSI enable, interrupt disable, link-training flags, VC negotiation pending, ACS enables, and per-vector MSI-X mask bits.
- Multi-bit fields describe capability values or selectors, including PCIe max payload/request size, link speed/width, ASPM/L1 controls, error severities, ECRC capabilities, VC arbitration, traffic-class maps, lane equalization presets, margining controls/status, and 32 GT/s control/status values.
- Capability-list registers consistently provide `CAP_ID`, `CAP_VER` where applicable, and `NEXT_PTR` masks. Software traversing capability structures depends on these fields matching the paired config-space offsets.
- Status fields for PCIe/AER, link state, lane equalization, margining, VC negotiation, and power management are read/clear or read-only in hardware, but this header itself does not encode access policy.

Because this is a generated mask header, the "state" lives in hardware registers; the file only records how software should isolate or position individual bits.

## Dependencies

Direct compile-time dependencies are minimal:

- The chunk is guarded by the file-level include guard defined outside this range.
- Register addresses for these names are defined separately in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk supplies only field layout, not addresses.
- The full header is included by at least AMDGPU NBIO and SMU source files such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- The same generated register families appear in related ASIC headers, for example NBIF/NBIO offset and mask headers for other versions. Those are useful for consistency checks but are not included by this file.

Runtime use depends on AMDGPU register read/write helpers, bitfield helper macros, and PCIe/NBIO programming paths outside this chunk. This chunk does not show those users directly.

## Risks

- Boundary risk: line 7583 starts in the middle of `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI`, and line 10033 starts but does not complete `BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`. Any merged file report must stitch those split definitions with adjacent chunks.
- Generated-header drift: masks and shifts must stay synchronized with `nbio_4_3_0_offset.h` and with hardware register XML/spec sources. Manual edits would be high risk because consumers rely on exact bit positions.
- Silent compile-time failure modes: wrong masks generally compile cleanly but can corrupt PCIe configuration, error handling, MSI/MSI-X routing, virtual-channel setup, lane equalization, or margining behavior at runtime.
- Width/suffix sensitivity: these macros mix 8-, 16-, and 32-bit fields while using C integer constants with an `L` suffix. Call sites must use suitable integer widths and must not assume all masks are 32-bit register masks.
- Repetition risk: `PSWUSCFG0_0` and `BIF_CFG_DEV0_RC0` have many parallel PCIe capability definitions with similar names but different prefixes and sometimes different applicable fields. Copy/paste or automated-generation mistakes can be hard to spot in review.
- Hardware-side semantics are not visible here. The header cannot distinguish read-only, write-one-to-clear, reserved, strap-derived, or side-effecting fields.

## Unresolved Cross-Chunk References

- The start of `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI` is in the previous chunk, along with VF15 vector 0 and vector 1 address-low context.
- The complete `RCC_DEV0_EPF0_VF15` address block begins before this chunk and should be summarized with earlier VF/PF/SR-IOV related chunks.
- The `PSWUSCFG0_0` block probably continues or has neighboring address definitions in the paired offset header outside this chunk. Its complete role needs correlation with the previous and next chunks of this same header.
- The `BIF_CFG_DEV0_RC0` root-complex block continues after line 10033. Device serial number, AER continuation, and later enhanced capabilities are unresolved here.
- Actual driver control paths using these masks are outside this header. The per-file report should correlate this mask chunk with `nbio_4_3_0_offset.h`, `nbio_v4_3.c`, and SMU PPT files that include the header.
