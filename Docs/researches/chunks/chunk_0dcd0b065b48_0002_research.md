# Chunk Research: chunk_0dcd0b065b48_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_4_1_sh_mask.h`, lines 4517-8506.

## Scope

This chunk is a generated-style register bitfield mask/shift section for AMD BIF 4.1 PCIe/PHY blocks. It contains only preprocessor `#define` constants; there are no functions, structs, enums, local variables, executable statements, or include directives in this range.

The range starts inside `PB0_RX_LANE5_CTRL_REG0`: the `RX_BACKUP_5` mask/shift pair is on lines 4515-4516 immediately before the chunk, while lines 4517-4522 contain the remaining fields for the same register. The range ends inside `PB0_PIF_PDNB_OVERRIDE_3`: only the TX PDNB enable/value fields are present on lines 8503-8506, and the RX/enable/power override fields continue after the chunk.

## APIs And Macro Surface

The public API provided by this chunk is a large set of C preprocessor constants following the local AMD register-header naming convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers combine these macros with register accessors and register address macros from companion BIF headers. Typical use is read-modify-write: clear a field with `&= ~FIELD_MASK`, then set encoded bits with `value << FIELD__SHIFT`.

Major register families in this chunk:

- `PB0_RX_LANE5` through `PB0_RX_LANE15`: lane-level RX control and SCI status override masks. Lane 5 is partial at chunk start; lanes 6-15 are complete in this range.
- `PB0_TX_GLB_*`: global TX control, lane skew, SCI status override, coefficient accept table, and TX override fields for PIF/PHY block 0.
- `PB0_TX_LANE0` through `PB0_TX_LANE15`: per-lane TX control, override, and SCI status override fields.
- `PB1_GLB_*`, `PB1_HW_DEBUG`, `PB1_STRAP_*`, `PB1_DFT_*`, `PB1_PLL_*`: global, debug, strap, DFT, and PLL register field definitions for PIF/PHY block 1.
- `PB1_RX_GLB_*` and `PB1_RX_LANE0` through `PB1_RX_LANE15`: RX global and per-lane control/status/override fields for block 1.
- `PB1_TX_GLB_*` and `PB1_TX_LANE0` through `PB1_TX_LANE15`: TX global and per-lane control/status/override fields for block 1.
- `PB0_PIF_*`: PIF control, pairing, powerdown, status, service-control, programmable-delay, and PDNB override fields for block 0.

Representative complete register groups and their line ranges:

- `PB0_TX_GLB_CTRL_REG0`, lines 4735-4758: TX timing, repeater reset values, stagger, clock gating, preset/coeff rounding, and frontend power behavior.
- `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG0`-`REG3`, lines 4853-5072: bit-per-entry coefficient accept table fields `ACCEPT_ENTRY_0` through `ACCEPT_ENTRY_109`.
- `PB1_GLB_CTRL_REG0`-`REG5`, lines 5769-5864: global backup, idle detect threshold, RX/TX bypass/debug selections, PLL display clock config, RX debug threshold bypasses, bandgap/debug controls, and RX APU debug controls.
- `PB1_GLB_SCI_STAT_OVRD_REG0`-`REG4`, lines 5865-6002: SCI update-ignore bits plus impedance, lock, mode, and frequency-divider status/override fields grouped by lane ranges 0-3, 4-7, 8-11, and 12-15.
- `PB1_PLL_RO_GLB_CTRL_REG0`, lines 6229-6274: ring-oscillator PLL global power, reset, startup, reference, calibration, and debug controls.
- `PB1_RX_GLB_CTRL_REG0`-`REG8`, lines 6445-6598: RX global DLL/LEQ/DFE/ELI/idle-detect/debug controls.
- `PB0_PIF_CNTL`, lines 8095-8142: serial config, FIFO resets, PHY command modes, RX detect behavior, DIVINIT, PLL binding, timing fields, lane RX enable gating, ramp wait, and RX-detect response mode.
- `PB0_PIF_SC_CTL`, lines 8301-8362: service-control operation bits, phase bits, and per-lane resume bits for lanes 0-15.

## Control Flow

There is no direct control flow in this chunk. The "control" effect is indirect: driver code uses these constants when manipulating hardware registers. Several fields imply sequencing state machines or control operations, for example:

- `PB0_PIF_SC_CTL__SC_*` fields select service-control operations such as calibration, RX detect, L1/L0 transitions, speed change, phases, and per-lane resume.
- `PB0_PIF_CNTL2__*_PRG_EN` fields enable programmable delay sources declared by `PB0_PIF_PRG0` through `PB0_PIF_PRG7`.
- Per-lane `*_OVRD_*_EN` plus `*_OVRD_*_VAL` fields use paired enable/value semantics: the enable bit determines whether the corresponding forced value affects hardware state.
- Global SCI status override fields use update-ignore bits (`IGNR_*_SCI_UPDT_*`) before exposing status-like values such as impedance, DLL lock, mode, frequency divider, power state, and coefficients.

One visible in-tree usage of this chunk's BIF 4.1-compatible field shape is in `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`, where `PB0_PIF_CNTL__LS2_EXIT_TIME_MASK` and `PB0_PIF_CNTL__LS2_EXIT_TIME__SHIFT` are used to clear and optionally set LS2 exit timing during a PIF PHY register update.

## State Modeled By The Macros

The chunk models hardware state rather than software state. Important state categories include:

- RX lane state: power state (`RXPWR_n`), electrical idle detect enable, preset hints, figure-of-merit controls, analog debug selection, boundary-scan enable, and power-safety override bits.
- TX lane state: TX power (`TXPWR_n`), margin/de-emphasis/coefficient status, PRBS/debug controls, data/clock/driver/frontend power override value/enable pairs, and lane skew controls.
- Global TX state: repeater reset values per PCIe generation, data clock gating, preset table bypass, coefficient rounding policy, coefficient accept table entries, and TX driver/impedance overrides.
- Global RX/PLL state: RX debug thresholds, DFE/LEQ/DLL controls, analog/bandgap debug selectors, PLL power/reset/calibration controls, and RO/LC PLL status override fields.
- Strap state: boot/configuration strap fields for global, TX, RX, PLL, and pin controls.
- PIF state: serial configuration, lane pairing for x2/x4/x8/x16 groupings, powerdown policy per lane group, programmable service/ramp/detect timings, service-control phase/resume bits, per-lane serial config disable bits, TX PHY status bits, and PDNB/RXEN/TXPWR/RXPWR overrides.

## Dependencies

This chunk depends on the rest of the generated register header set for useful interpretation:

- Register address macros such as `ixPB0_PIF_CNTL` are defined in companion BIF register offset headers, not in this range.
- Higher-level register accessors such as `RREG32_PCIE_PORT`, `si_pif_phy0_rreg`, and `si_pif_phy0_wreg` live in AMDGPU driver code, not in this header.
- Adjacent chunks are required for complete register records at both boundaries: `PB0_RX_LANE5_CTRL_REG0` begins before line 4517, and `PB0_PIF_PDNB_OVERRIDE_3` continues after line 8506.
- Sibling ASIC-version headers (`bif_3_0_sh_mask.h`, `bif_5_0_sh_mask.h`, etc.) define similar macro names with version-specific field availability and formatting. Consumers must include the header matching the active ASIC generation.

## Risks And Edge Cases

- Because the file is generated-style macro data, manual edits are high risk. A typo in either mask or shift silently corrupts hardware register programming.
- Boundary splits are easy to mishandle in chunked analysis. `PB0_RX_LANE5_CTRL_REG0` and `PB0_PIF_PDNB_OVERRIDE_3` are incomplete in this range.
- Some repeated register layouts are patterned across 16 lanes. Copy/paste or generation errors would likely be subtle, especially lane-number suffix mismatches.
- Several masks use high bits up to `0x80000000`. These constants are unsuffixed hexadecimal integers, so downstream use should avoid signedness-sensitive arithmetic and should generally operate on unsigned register values.
- Value fields are not self-validating. For example, 3-bit power/timing fields and 18-bit programmable delay fields rely on callers to pre-mask or otherwise supply values within the field width before shifting.
- Enable/value pairs must be used consistently. Setting an override value without setting its matching override-enable bit may be intentionally inert; setting enable bits accidentally may force PHY state.
- The chunk contains odd-looking generated names with doubled/tripled underscores, such as `STRAP_RX_TRK_MODE_0__MASK` and `STRAP_RX_TRK_MODE_0___SHIFT`. These are part of the exported macro surface and should not be normalized without checking all users.

## Unresolved Cross-Chunk References

- Lines 4515-4516 before this chunk define `PB0_RX_LANE5_CTRL_REG0__RX_BACKUP_5_MASK` and `PB0_RX_LANE5_CTRL_REG0__RX_BACKUP_5__SHIFT`, completing the register that begins before the requested range.
- Lines after 8506 complete `PB0_PIF_PDNB_OVERRIDE_3` with RX PDNB, RXEN, TXPWR, and RXPWR override enable/value fields, and then continue into subsequent `PB0_PIF_PDNB_OVERRIDE_n` registers.
- This chunk includes only `PB0_PIF_*` definitions near the end. Corresponding `PB1_PIF_*` definitions are expected elsewhere in the file and are needed for code paths that program PHY block 1, as shown by nearby `si.c` logic using `PB1_PIF_CNTL`.
- Register offset definitions (`ix...`) and any semantic documentation for field encodings are outside this chunk, so exact numeric meanings for encoded fields such as power states, modes, coefficient IDs, PLL states, and service-control phases remain unresolved here.
