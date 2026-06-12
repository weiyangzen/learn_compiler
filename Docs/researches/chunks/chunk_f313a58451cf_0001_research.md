# Chunk Research: chunk_f313a58451cf_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 1-8653

## Scope

This chunk is the opening portion of the Realtek RTW89 RTL8852C PHY table source. It contains the file license/header includes, two complete baseband table arrays, and the beginning of the RF path-A register table:

- `rtw89_8852c_phy_bb_regs[]`, lines 9-1921, complete in this chunk.
- `rtw89_8852c_phy_bb_reg_gain[]`, lines 1923-2538, complete in this chunk.
- `rtw89_8852c_phy_radioa_regs[]`, beginning at line 2540 and still open at line 8653.

The file includes `phy.h`, `reg.h`, and `rtw8852c_table.h`. The local arrays are `static const struct rtw89_reg2_def`, where `struct rtw89_reg2_def` is a simple `{ u32 addr; u32 data; }` pair defined in `core.h`.

## APIs And Data Exposed

No functions are defined in this chunk. The visible API surface is data-only:

- The static arrays are later wrapped by exported `const struct rtw89_phy_table` objects near the end of the same source file, outside this chunk.
- `rtw8852c_table.h` declares the public table objects: `rtw89_8852c_phy_bb_table`, `rtw89_8852c_phy_bb_gain_table`, `rtw89_8852c_phy_radioa_table`, `rtw89_8852c_phy_radiob_table`, `rtw89_8852c_phy_nctl_table`, and other non-CR tables.
- `rtw8852c.c` wires the public objects into the chip descriptor: `.bb_table`, `.bb_gain_table`, `.rf_table`, and `.nctl_table`. In that descriptor, the RF table array is ordered `{&rtw89_8852c_phy_radiob_table, &rtw89_8852c_phy_radioa_table}` even though the public table objects themselves set their `rf_path`.

Within this chunk, entry counts by textual `{0x...,` pairs are approximately:

- `rtw89_8852c_phy_bb_regs[]`: 2061 register/data pairs.
- `rtw89_8852c_phy_bb_reg_gain[]`: 662 register/data pairs.
- `rtw89_8852c_phy_radioa_regs[]` portion through line 8653: 8051 register/data pairs.

## Control Flow

The chunk itself has no executable control flow beyond static initialization. Runtime behavior is controlled by generic PHY loaders in `phy.c`:

- `rtw89_phy_init_bb_reg()` selects the firmware-provided BB table if present, otherwise uses `chip->bb_table`, then calls `rtw89_phy_init_reg()` with `rtw89_phy_config_bb_reg()`.
- `rtw89_phy_init_bb_reg()` loads the BB gain table through `chip->phy_def->config_bb_gain`, which for AX-style chips decodes the synthetic gain-table address into packed fields.
- `rtw89_phy_init_rf_reg()` iterates RF paths, selects firmware-provided RF tables if present, otherwise uses `chip->rf_table[path]`, and calls `rtw89_phy_init_reg()`. For RTL8852C RF tables, the table wrapper uses `rtw89_phy_config_rf_reg_v1()`.
- `rtw89_phy_init_reg()` first scans a leading headline section. Addresses whose high nibble is `0xf` are package/CV/RFE headline selectors. It chooses a target by efuse RFE type and chip cut version, then interprets later high-nibble markers as conditional branches: `0x8` if, `0x9` elif, `0xa` else, `0xb` end, and `0x4` check.

The prominent marker pairs in this chunk, such as `0xF0FF0000`, `0xF03300FF`, `0x80ff0000`, `0x903300ff`, `0xA0000000`, `0xB0000000`, and `0x40000000`, are not ordinary MMIO/RF addresses. They are consumed by the generic table interpreter as headline, branch, branch end, or target-check metadata. Ordinary-looking BB addresses such as `0x4000`-range and `0x7000`-range entries are written by `rtw89_phy_write32()`. RF addresses such as `0x030`, `0x03F`, `0x10030`, and other small or extended RF encodings are written through the RF path-specific writer.

## State Mutated At Runtime

The static arrays are immutable, but the loaders mutate device state and hardware:

- BB entries are written to PHY/BB registers by `rtw89_phy_write32()`. If DBCC is enabled, the same BB table is replayed for PHY1 with a PHY0-to-PHY1 address offset.
- BB gain entries populate `rtwdev->bb_gain.ax`, including LNA/TIA gain error, RPL offsets, bypass values, and OP1DB values. The packed address fields encode config type, gain band, RF path, bandwidth, RX subcarrier start, or table subtype.
- RF path-A entries are written through `rtw89_phy_config_rf_reg_v1()`, which calls `rtw89_write_rf()` with `RFREG_MASK`. Extended RF entries with address `>= 0x100` are also accumulated into firmware H2C RF register pages.
- Conditional table metadata depends on `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv`, and in some paths `rtwdev->hal.acv`.

## Dependencies

This chunk depends on several definitions and behaviors outside the chunk:

- `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `enum rtw89_rf_path`, and chip descriptor fields from `core.h`.
- PHY table condition macros and helper accessors from `phy.h`: `get_phy_headline()`, `get_phy_target()`, `get_phy_compare()`, `get_phy_cond()`, `get_phy_cond_rfe()`, `get_phy_cond_cv()`, and condition constants.
- Register write helpers and RF masks from `phy.c`, `reg.h`, and related RTW89 core code.
- `rtw8852c_table.h` for external declarations consumed by RTL8852C chip setup and RFK code.
- Later portions of `rtw8852c_table.c`, which close `rtw89_8852c_phy_radioa_regs[]`, define RF path-B and NCTL arrays, define power/TSSI/RFE tables, and create the public `rtw89_phy_table` wrappers.

## Risks

- The file is generated-style calibration data. A single mistyped address, conditional marker, or value can silently alter PHY, RF, gain, or regulatory behavior.
- Conditional markers share the same `addr` field as hardware addresses. Moving, deleting, or misordering marker pairs can change which package/CV/RFE branch is loaded.
- The BB gain table uses packed synthetic addresses rather than hardware addresses. Edits require understanding `union rtw89_phy_bb_gain_arg`; otherwise data may be decoded into the wrong path, band, bandwidth, or gain bucket.
- `rtw89_8852c_phy_radioa_regs[]` is split by this chunk boundary. Line 8653 ends in the middle of a repeated write sequence to RF address `0x10030`; reviewing or modifying this partial sequence without the continuation can corrupt RF initialization.
- The RF loader stores extended RF entries into bounded H2C pages. Table growth outside the expected firmware page capacity can trigger warnings or failed H2C RF config.
- Because the arrays are static and exposed only through wrapper objects later in the file, compile-time breakage may be limited to syntax/type errors; semantic calibration regressions are likely to require device-level testing.

## Unresolved Cross-Chunk References

- The remainder of `rtw89_8852c_phy_radioa_regs[]` continues after line 8653 and must be read to understand the full path-A RF programming sequence.
- `rtw89_8852c_phy_radiob_regs[]`, `rtw89_8852c_phy_nctl_regs[]`, TSSI/DBW, tracking, and RFE parameter data are outside this chunk.
- Public wrappers for the arrays in this chunk are near the end of the file, outside this line range. This chunk only contains their backing arrays.
- Any comparison between RF path-A and RF path-B programming is unresolved because path-B starts later in the source.
- The meaning of individual Realtek calibration constants is hardware/firmware-specific and not documented in this chunk; only their loader semantics are visible from nearby shared code.
