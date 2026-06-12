# Chunk Research: chunk_918455e39fb3_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 25052-28995

## Scope And Shape

This chunk is a generated-style C preprocessor register-field map for AMD BIF/PCIe ASIC registers. It contains 3,944 `#define` directives and no functions, structs, enums, storage definitions, include guards, or executable control flow. The exported surface is entirely macro constants named as:

- `<register>__<field>_MASK`
- `<register>__<field>__SHIFT`

The line window begins in the middle of `PSX81_WRP` wrapper strap/link-training definitions and ends mid-register at `PSX80_PHY0_TX_DFX_LANE1__felb_en_MASK`, so both ends depend on adjacent chunks for complete register groups.

## API Surface

The API visible in this chunk is a large set of bit masks and shifts consumed by AMDGPU register access helpers elsewhere in the driver. Typical consumers combine these constants with register address macros from related `*_d.h` headers and field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or manual mask/shift operations.

Major exported macro families in this line range:

- `PSX81_WRP_*` lines 25052-25348: wrapper-level PCIe/BIF strap, port, lane-count, efuse, scratch, DTM, delayline, IMPCTL, register-adapter, and BIOS timer fields.
- `RFE_*` lines 25349-25414: RFE warm reset, soft reset, IMP reset, client/master reset triggers, power-down commands/status, master command status timers, timeout status, and IMP arbiter status/control.
- `PSX80_BIF_*` lines 25415-26546: BIF PCIe, link-manager, CPM, PRBS, performance counter, strap, and software reset fields for the PSX80 instance.
- `PSX81_BIF_*` lines 26547-27678: a parallel BIF field set for PSX81, largely mirroring the PSX80 BIF fields with the instance prefix changed.
- `PSX80_PHY0_COM_*` lines 27679-27858: PHY common fuse, DFX, lane power-management, equalization/adaptation, CDR, deemphasis, test-debug, and electrical-idle fields.
- `PSX80_PHY0_RX_*` lines 27859-28938: RX command/control, DLL, receive control, test, electrical-idle, adaptation, FOM calculation, adaptation bypass, debug bypass, and adaptation debug fields, with broadcast plus per-lane variants.
- `PSX80_PHY0_TX_*` lines 28939-28995: start of TX command-bus power-gating and DFX test/observation fields, ending before the `PSX80_PHY0_TX_DFX_LANE1` register is complete.

There are also full-width register field macros, for example scratch, efuse, PRBS counter, last-TLP, and performance count registers use `0xffffffff` masks with zero shifts.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time textual substitution of masks and shifts.

The implied hardware configuration/control flows are visible through register grouping:

- Strap and link-training fields describe boot/configuration values for PCIe link speed, hot plug, ASPM, function capabilities, atomic operations, SR-IOV, ARI, PASID/ATS/page-request, ECRC, and miscellaneous PCIe capability advertisement.
- Reset fields separate command/status from enable/control masks, suggesting software sequences that assert reset bits, poll status bits, and coordinate register/config/mux/hold-training transfer modes.
- Performance counter fields provide event selection, port selection, global count enable/reset/shadow write, and 32-bit counter reads across clocks such as `TXCLK`, `MST_R_CLK`, `MST_C_CLK`, `SLV_R_CLK`, `SLV_S_C_CLK`, `SLV_NS_C_CLK`, and `TXCLK2`.
- PHY RX/TX debug fields expose broadcast writes plus per-lane overrides for power, receive control, adaptation, bypass, PRBS/test, electrical idle, FOM requests/responses, and DFX observation/loopback.

## State Represented

The macros describe bit-level hardware state, not C state. Important state groups include:

- PCIe link and configuration state: previous link-controller states, operating/detected link widths, inactive/turn-on lane masks, RX/TX TLP capture registers, NAK counters, buffer/decode/deskw/skew status, and physical-layer error status.
- Power and clock state: BIF link-manager power control, CPM state/timers, powerdown command/status, memory light-sleep/shutdown/deep-sleep enables, clock-gating timers, and PHY lane power-management.
- Reset state: RFE warm/soft reset controls, BIF software reset command/control/status bits, atomic reset/reconfigure bits, and per-subblock reset masks.
- Test/debug state: PRBS enable/status/error counters, debug port/lane selection, DTM deterministic timing, delayline controller command/status, PHY adaptation debug buses, RX FOM, electrical idle diagnostics, and TX/RX DFX controls.
- One-time/static configuration state: efuse fields, strap fields, I2C debug address/data expansion, PCIe capability straps, and function-0 capability enables.

## Dependencies

This chunk depends on the rest of `bif_5_1_sh_mask.h` for complete macro families. It begins after earlier `PSX81_WRP_BIF_STRAP_MISC_PORT_D` fields have already started and ends before `PSX80_PHY0_TX_DFX_LANE1` is finished.

External dependencies are implicit:

- Register address definitions for these masks are expected in sibling AMD ASIC register headers, commonly matching the same BIF 5.1 block and naming the same registers without field suffixes.
- AMDGPU code must know whether it is targeting `PSX80`, `PSX81`, wrapper (`WRP`), RFE, BIF, or PHY0 register spaces before applying a mask.
- Accessor macros/functions elsewhere must perform read-modify-write safely for non-full-width fields, since this header only supplies masks and shifts.
- Hardware documentation or generated register metadata is the authority for field meanings, reset values, access permissions, and side effects; this header only captures bit positions.

## Risks And Edge Cases

- Because this is a generated mask header, manual edits are high risk: a single incorrect hex mask or shift silently changes hardware programming.
- Many PSX80 and PSX81 BIF register groups are mirrored. Copy/paste or generator drift between the two instance prefixes would be hard to detect by type checking because all values are plain macros.
- Several field names include repeated words such as `MASK_MASK`, for example PRBS error mask fields. These are probably generator-preserved names rather than C macro mistakes, but consumers must use the exact identifiers.
- Broadcast and per-lane PHY registers share the same field layouts. A caller using a broadcast macro with a lane register address, or vice versa, would compile but may target unintended hardware.
- Full-width `0xffffffff` fields must be treated as whole-register values; combining them in read-modify-write helpers designed for narrow fields can overwrite unrelated status or control bits.
- Status and debug fields may be read-only, sticky, write-one-to-clear, or side-effectful in hardware, but access semantics are not encoded in this file.
- The chunk boundary at line 28995 cuts through the `PSX80_PHY0_TX_DFX_LANE1` field set, leaving its `__SHIFT` for `felb_en` and later TX DFX lane fields unresolved here.

## Unresolved Cross-Chunk References

- Lines before 25052 are needed to complete the `PSX81_WRP_BIF_STRAP_MISC_PORT_D` and preceding wrapper port/register groups.
- Lines after 28995 are needed to complete `PSX80_PHY0_TX_DFX_LANE1` and likely remaining TX DFX lane groups for lanes 2-7 or additional TX PHY register families.
- The merged per-file report should reconcile PSX80/PSX81 mirrored register groups across this chunk and adjacent chunks to determine whether the duplication is complete and intentionally symmetric.
- The source-tree-aligned report should connect these mask macros to sibling address headers and AMDGPU call sites that actually program BIF/PCIe/PHY registers.
