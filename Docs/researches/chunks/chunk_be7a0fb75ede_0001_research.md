# Chunk Research: chunk_be7a0fb75ede_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`  
Line range: 1-8072

## Scope And Role

This chunk is the opening portion of the Realtek `rtw89` RTL8852B PHY table source. It contains only table data, no executable functions. The data is compiled into static `struct rtw89_reg2_def` arrays that the common rtw89 PHY initialization code later walks to program baseband and RF registers for the RTL8852B chip.

The chunk includes:

- File prologue and includes for `phy.h`, `reg.h`, and `rtw8852b_table.h`.
- The complete `rtw89_8852b_phy_bb_regs[]` baseband register table, lines 9-1023.
- The complete `rtw89_8852b_phy_bb_reg_gain[]` BB gain/offset table, lines 1025-1092.
- The complete `rtw89_8852b_phy_radioa_regs[]` RF path A table, lines 1094-7134.
- The beginning of `rtw89_8852b_phy_radiob_regs[]`, lines 7136-8072 in this chunk, with the array continuing beyond the chunk boundary.

The public wrapper objects for these arrays are not in this chunk; they are defined near the end of the same file. In the visible later context, `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, and `rtw89_8852b_phy_radiob_table` reference the arrays declared here.

## APIs And Data Exposed

The chunk directly declares internal static arrays:

- `static const struct rtw89_reg2_def rtw89_8852b_phy_bb_regs[]`
  - Each row is `{ addr, data }`.
  - Used as ordinary BB CR writes through `rtw89_phy_config_bb_reg()`.
  - Contains a large flat sequence of BB register addresses such as `0x4000`-style PHY offsets, path-paired ranges, and late writes to addresses such as `0x0f0`, `0x0f4`, and `0x0f8`.

- `static const struct rtw89_reg2_def rtw89_8852b_phy_bb_reg_gain[]`
  - Encodes BB gain metadata in the `addr` field, not plain MMIO offsets.
  - The parser treats the `addr` as `union rtw89_phy_bb_gain_arg`, with packed fields for type/rx subchannel, path, gain band, and config type.
  - The data populates AX-generation gain-error, replacement-offset, bypass, and OP1dB tables in `rtwdev->efuse`.

- `static const struct rtw89_reg2_def rtw89_8852b_phy_radioa_regs[]`
  - A complete RF path A initialization stream.
  - Starts with 12 headline rows whose top address nibble is `0xf`; these define selectable RFE/CV cases for `rtw89_phy_sel_headline()`.
  - After the headline rows, rows are interpreted by the generic conditional PHY table walker and then written with RF path A semantics.

- `static const struct rtw89_reg2_def rtw89_8852b_phy_radiob_regs[]`
  - Starts RF path B with the same style of 12 headline rows as path A.
  - The visible portion includes initial direct RF register programming and the beginning of large conditional sections.
  - The array is not closed in this chunk; later chunks must complete it before the exported wrapper can compute `ARRAY_SIZE()`.

The arrays become externally reachable through declarations in `rtw8852b_table.h` and through `rtw8852b.c`, where RTL8852B chip info assigns:

- `.bb_table = &rtw89_8852b_phy_bb_table`
- `.bb_gain_table = &rtw89_8852b_phy_bb_gain_table`
- `.rf_table = { &rtw89_8852b_phy_radioa_table, &rtw89_8852b_phy_radiob_table }`

## Control Flow

There is no local control flow in this chunk, but the data drives control flow in `phy.c`.

For BB initialization:

1. `rtw89_phy_init_bb_reg()` selects `chip->bb_table`, or a firmware element override if present.
2. It calls `rtw89_phy_init_reg()` with `rtw89_phy_config_bb_reg`.
3. The table walker scans optional headline entries. The BB table in this chunk starts with a normal register row, not a `0xf...` headline row, so the whole table is applied unconditionally.
4. `rtw89_phy_config_bb_reg()` writes each row with `rtw89_phy_write32()`, adding the PHY0/PHY1 offset when DBCC initialization repeats the table for PHY1.
5. After BB writes, `rtw89_phy_init_bb_reg()` initializes TX power units, applies `bb_gain_table` through the chip generation's `config_bb_gain`, then resets BB.

For BB gain initialization:

1. `rtw89_phy_init_bb_reg()` selects `chip->bb_gain_table`.
2. For RTL8852B, the AX PHY generation uses `rtw89_phy_config_bb_gain_ax`.
3. The gain parser decodes each `addr` into packed fields:
   - `cfg_type == 0`: gain-error values.
   - `cfg_type == 1`: replacement offsets for bandwidth/subchannel combinations.
   - `cfg_type == 2`: gain bypass controls.
   - `cfg_type == 3`: LNA/TIA OP1dB tables.
   - `cfg_type == 4`: eFEM/RFE-type-specific handling; ignored unless `efuse->rfe_type >= 50`, then currently warns through the default path.
4. Unlike BB CR rows, these rows primarily mutate driver-side calibration state rather than directly writing one register per row.

For RF initialization:

1. `rtw89_phy_init_rf_reg()` iterates RF paths from `RF_PATH_A` up to `chip->rf_path_num`.
2. It selects `chip->rf_table[path]`, or a firmware element override if present.
3. The visible later wrapper gives path A and path B `.config = rtw89_phy_config_rf_reg_v1`.
4. `rtw89_phy_init_reg()` first scans headline rows whose high nibble is `0xf`.
5. It selects one headline by matching the device's `efuse.rfe_type` and hardware CV, falling back to RFE match with don't-care CV, then max CV for matching RFE, then max CV for don't-care RFE.
6. The remaining rows are interpreted as a small branch language:
   - Top nibble `0x8`: branch-if target.
   - Top nibble `0x9`: branch-elif target.
   - Top nibble `0xa`: else.
   - Top nibble `0xb`: branch end.
   - Top nibble `0x4`: conditional check against the selected headline target.
   - Other rows: real configuration rows, emitted only while the current branch is matched.
7. `rtw89_phy_config_rf_reg_v1()` writes real rows with `rtw89_write_rf(rtwdev, rf_path, reg->addr, RFREG_MASK, reg->data)`. Rows with `addr >= 0x100` are also stored into the RF register H2C batch structure for firmware-side RF config submission.

The compact RF conditional idiom is visible throughout the path A table and the beginning of path B. For example, `0x80010000` or `0x90020000` rows open branch alternatives, `0x40000000` rows perform the match check, and subsequent normal RF address rows such as `0x03f` are the values conditionally applied.

## State And Invariants

Persistent state affected by this chunk is mostly hardware state and initialization metadata:

- BB register state for RTL8852B PHY common blocks and per-path duplicated regions.
- Driver-side BB gain calibration fields in `rtwdev->efuse`, including gain errors, replacement offsets, bypass settings, and OP1dB gain tables.
- RF path A state across low RF register addresses and high virtual/extended addresses.
- RF path B state starts here but is incomplete at line 8072.
- RF H2C staging data for RF rows with addresses at or above `0x100`, populated while RF tables are applied.

Important invariants:

- The row order is significant. These are initialization scripts, not unordered maps; repeated writes to the same address intentionally overwrite or select banks/pages.
- BB table rows in this chunk rely on the AX PHY base offset (`rtw89_phy_gen_ax.cr_base = 0x10000`) when written through `rtw89_phy_write32()`.
- RF table rows rely on `.rf_path` from the later wrapper object, not from the raw array. Path A and path B contain similar-looking data but are written to different RF paths.
- RF headline rows must precede all non-headline rows. `rtw89_phy_sel_headline()` stops scanning at the first row whose high nibble is not `0xf`.
- Branch-control rows depend on the top address nibble. A data row whose address accidentally begins with `0x8`, `0x9`, `0xa`, `0xb`, or `0x4` would be interpreted as control flow by `rtw89_phy_init_reg()`, not as a direct RF write.
- `rtw89_phy_config_rf_reg_v1()` does not implement the old delay sentinels `0xf9`-`0xfe`; this table format depends on v1 RF semantics and conditional flow rows, not on delay rows.

## Dependencies

Direct local includes:

- `phy.h`
  - Defines PHY table condition/headline helpers such as `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, and branch constants.
  - Declares `rtw89_phy_config_rf_reg_v1()`, `rtw89_phy_init_bb_reg()`, and `rtw89_phy_init_rf_reg()`.
  - Provides the AX PHY generation hooks that include `config_bb_gain`.

- `reg.h`
  - Supplies register definitions used elsewhere in this translation unit. This chunk itself mostly uses numeric register addresses.

- `rtw8852b_table.h`
  - Declares the public RTL8852B table wrapper objects defined later in the same file.

Important type/function dependencies outside this chunk:

- `struct rtw89_reg2_def` in `core.h`, with `u32 addr` and `u32 data`.
- `struct rtw89_phy_table` in `core.h`, which wraps these arrays with element counts, RF path, and optional config callback.
- `rtw89_phy_init_reg()` in `phy.c`, the generic table walker for headline selection and conditional branch execution.
- `rtw89_phy_config_bb_reg()` in `phy.c`, the direct BB register writer.
- `rtw89_phy_config_bb_gain_ax()` in `phy.c`, the AX-generation BB gain parser used by RTL8852B.
- `rtw89_phy_config_rf_reg_v1()` in `phy.c`, the RF writer for the later path A/path B wrappers.
- `rtw8852b.c`, which attaches the wrapper tables to RTL8852B chip info.
- Firmware element loading in `fw.c`, which can replace built-in BB, BB gain, or RF tables with firmware-provided table elements. The built-in arrays here are the fallback/default tables.

## Risks And Edge Cases

- The file is generated-style calibration data with little semantic naming. A one-value edit can alter RF/BB behavior without any compile-time indication beyond type correctness.
- The RF path B table is split by the chunk boundary. A reviewer cannot validate path B balance, final branch termination, or array closure from this chunk alone.
- The RF conditional language is encoded in numeric address high nibbles. Misplacing an `0x40000000` check row, `0xa...` else row, or `0xb...` end row can silently skip or over-apply many RF writes for specific RFE/CV variants.
- The path A and path B tables start similarly but are not guaranteed to be identical. Copying edits between them without checking path-specific values risks breaking one RF chain.
- BB gain rows use packed addresses as metadata. Treating them as ordinary registers would be wrong; conversely, changing field packing in `union rtw89_phy_bb_gain_arg` would reinterpret every row in `rtw89_8852b_phy_bb_reg_gain[]`.
- `rtw89_phy_config_bb_gain_ax()` bounds-checks gain band and path, so malformed rows may be dropped rather than written. That avoids memory corruption but may leave calibration incomplete with minimal local evidence.
- RF v1 rows with `addr >= 0x100` are written and also stored for firmware H2C batching. If the table contains conditional high-address rows, their firmware-side effects depend on the same branch selection as direct RF programming.
- `rtw89_phy_init_reg()` returns early with a warning if an `else` is reached before any branch target matched. Malformed RF conditional groups can abort the rest of a path's table.
- The BB table is unconditional; there is no RFE/CV gating in lines 9-1023. Any values that should vary by package or cut must be handled in later RF/BB gain tables or elsewhere.

## Unresolved Cross-Chunk References

- `rtw89_8852b_phy_radiob_regs[]` continues past line 8072 and is not closed in this chunk. Later chunks must describe the remainder of path B and whether its branch groups close correctly.
- The public wrapper objects for all arrays in this chunk are outside the chunk near the file tail. The visible later context shows wrappers, but their exact line-range ownership belongs to another chunk.
- `rtw89_8852b_phy_nctl_regs[]`, TX power-by-rate data, TX power tracking tables, transmit shape limits, regulatory power limits, and `rtw89_8852b_dflt_parms` are later in the same file and not part of this chunk.
- Detailed meaning of most numeric BB/RF addresses is not recoverable from this chunk alone; it depends on Realtek hardware documentation and common rtw89 register definitions.
- Runtime sequencing relative to MAC/firmware initialization, RFK calibration, TSSI tables, and channel switching lives in other RTL8852B source files such as `rtw8852b.c`, `rtw8852b_common.c`, and RFK table sources.
