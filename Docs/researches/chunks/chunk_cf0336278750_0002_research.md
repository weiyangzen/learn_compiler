# Chunk Research: chunk_cf0336278750_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`  
Line range: 8207-15452

## Scope and Purpose

This chunk is a middle slice of the static RF Radio A initialization table for the Realtek RTW89 8852A wireless driver. It is inside:

`static const struct rtw89_reg2_def rtw89_8852a_phy_radioa_regs[]`

The table is exported later through `rtw89_8852a_phy_radioa_table` with `rf_path = RF_PATH_A`. The entries in this range are not functions or ordinary procedural code; they are interpreted by the common PHY table loader in `phy.c` and become conditional RF register writes during RF initialization.

The requested range starts in the middle of a conditional record for RF register `0x03F` and ends in the middle of another conditional record. Most visible entries repeatedly program RF register `0x03F` under selected RFE/CV package conditions, with `0x033` acting as a changing RF-side index/selector. A smaller transition around lines 13615-13617 writes RF register `0x0EE` and restarts the `0x033` sweep.

## APIs

The chunk contributes data to the following public table API:

- `rtw89_8852a_phy_radioa_table`, a `const struct rtw89_phy_table` exposed by `rtw8852a_table.h`.
- Its backing array is `rtw89_8852a_phy_radioa_regs[]`, whose element type is `struct rtw89_reg2_def`.
- The table is consumed by `rtw89_phy_init_rf_reg()`, which selects the chip RF table for each RF path and passes each matching entry to `rtw89_phy_config_rf_reg()` unless a chip-specific table callback overrides it.
- For this 8852A Radio A table, ordinary data entries are written through `rtw89_write_rf(rtwdev, RF_PATH_A, reg->addr, 0xfffff, reg->data)` in the default RF config path.

The visible data vocabulary is dominated by:

- RF register writes: `{0x033, ...}`, `{0x03F, ...}`, and the two visible `{0x0EE, ...}` writes.
- Conditional branch opcodes encoded in the high nibble of the `addr` field: `0x80010000`, `0x900...`, `0xA0000000`, and `0xB0000000`.
- Conditional check records encoded as `{0x40000000, 0x00000000}` after each branch selector.

This chunk defines no callable C API, but it materially affects the runtime RF programming sequence selected for RTL8852A path A.

## Control Flow

The runtime control flow is supplied by the PHY table interpreter, not by this file directly.

At RF initialization, `rtw89_phy_init_rf_reg()` iterates RF paths, chooses the path table, and calls `rtw89_phy_init_reg()`. That helper first selects a headline entry from the start of the table based on `rtwdev->efuse.rfe_type` and `rtwdev->hal.cv` or `rtwdev->hal.acv`, then scans the non-headline records. During that scan:

- `PHY_COND_BRANCH_IF` (`0x8...`) and `PHY_COND_BRANCH_ELIF` (`0x9...`) load a candidate target.
- `PHY_COND_CHECK` (`0x4...`) compares the candidate target with the selected headline target and decides whether following data entries are active.
- `PHY_COND_BRANCH_ELSE` (`0xA...`) activates fallback behavior if an earlier branch matched.
- `PHY_COND_BRANCH_END` (`0xB...`) resets matching state for the next conditional block.
- Any entry whose high nibble is not a condition is passed to the RF config callback when the current condition is matched.

Within this chunk, the repeated local pattern is:

1. Program selector register `0x033` with an increasing index-like value.
2. Open a conditional branch for a target such as `0x80010000` or `0x90010001`.
3. Immediately emit a `0x40000000` check record.
4. Emit one or more `0x03F` RF register writes for the matched package target.
5. Continue through `0x900...` alternatives, then use `0xA0000000`/`0xB0000000` to close the block.

The chunk starts at line 8207 after the `0x033 = 0x12` selector has already been set by the prior chunk, and it ends at line 15452 after a trailing `0x90340002` branch/check pair whose corresponding `0x03F` data appears after this chunk.

## State and Data Model

This chunk stores immutable driver data in kernel `.rodata`. The mutable state is external:

- `rtwdev->efuse.rfe_type` selects the RFE portion of the condition target.
- `rtwdev->hal.cv` or `rtwdev->hal.acv` selects the cut/version portion, depending on chip behavior.
- The RF table's `rf_path` field forces ordinary writes in this array to RF path A.
- `rtw89_fw_h2c_rf_reg_info` may accumulate RF register writes for firmware H2C RF configuration after direct writes, depending on the RF config path.

Visible table state in this slice:

- The range contains 7246 `struct rtw89_reg2_def`-style entries by line count/pair parsing.
- `0x03F` appears as the main programmed RF register, with 3467 visible writes.
- `0x033` appears 203 times as a selector/index register. The first complete visible selector block starts at `0x13` on line 8233; the last complete selector seen before the chunk end is `0x55` on line 15415. A second sweep starts at `0x00` on line 13617 after the `0x0EE` writes.
- `0x0EE` appears twice at lines 13615-13616 with values `0x00000000` and `0x00004000`, marking an internal mode/bank transition before the selector sweep restarts.
- Conditional records include repeated RFE/CV targets for RFE values encoded as `0x01`, `0x02`, `0x03`, `0x25`, `0x26`, `0x32`, `0x33`, `0x34`, `0x35`, and `0x36`, each commonly emitted for CV/package suffixes `0x01` and `0x02`.

The actual semantic meaning of individual `0x03F` values is not documented in this table file. They appear to be vendor-provided RF calibration/programming constants selected by package/channel/index state.

## Dependencies

Direct source dependencies for this table file are:

- `phy.h`, for `struct rtw89_reg2_def`, `struct rtw89_phy_table`, RF path constants, and PHY condition decoding macros.
- `reg.h`, included by the table source but not directly referenced by symbolic register names in this chunk.
- `rtw8852a_table.h`, which declares the exported table objects.

Runtime dependencies are:

- `rtw89_phy_init_rf_reg()` and `rtw89_phy_init_reg()` in `phy.c`, which implement headline selection and conditional table scanning.
- `rtw89_phy_config_rf_reg()` in `phy.c`, which handles delay pseudo-registers and writes ordinary RF entries.
- `rtw89_write_rf()` and the chip RF write operation, which perform the actual path-A RF register access.
- EFUSE and HAL state (`rfe_type`, `cv`, and possibly `acv`) that decide which conditional records are applied.
- Firmware RF H2C support, because RF writes may also be stored and sent through `rtw89_phy_config_rf_reg_fw()` after table scanning.

## Risks and Edge Cases

The biggest risk is that this table is dense hardware programming data with almost no symbolic names. Small changes to any address, condition opcode, selector value, or RF constant can silently alter RF calibration behavior for a specific RFE/CV combination.

Conditional structure integrity matters. The loader maintains `is_matched` and `target_found` state across branch, check, else, and end records. Missing or reordered `0x40000000`, `0xA0000000`, or `0xB0000000` entries can cause the wrong package-specific RF write to execute or can trigger the loader warning path for failed CR loading.

The chunk boundaries are unsafe for standalone editing. Line 8207 begins after the condition selector that controls the visible `0x03F` writes, and line 15452 ends before the data write for the trailing branch. Any verification or transformation must include adjacent chunks to preserve complete conditional blocks.

The values are path-specific. This array is exported as the Radio A table, while a separate `rtw89_8852a_phy_radiob_regs[]` table begins much later for RF path B. Mirroring edits between A and B without confirming the corresponding Radio B chunk would be risky.

The RF config path has a `noio` mode and firmware offload accumulation. Direct RF writes, no-I/O storage behavior, and firmware H2C packaging do not all treat entries identically, especially for special delay addresses. This chunk does not contain delay pseudo-registers (`0xf9`-`0xfe`), but it does contain condition opcodes that must be interpreted before config callbacks see ordinary data.

## Unresolved Cross-Chunk References

- The definition of `rtw89_8852a_phy_radioa_regs[]` starts at line 1213, outside this chunk. Its headline entries determine which `0x8...`/`0x9...` targets in this chunk match a given device.
- Lines 8187-8206 in the previous chunk set up the `0x033 = 0x12` block that this chunk continues at line 8207.
- Lines 15453-15460 in the next chunk complete the conditional block that is cut off at line 15452.
- The Radio A table continues until line 21600, so later RF selector sweeps and closing table state are outside this chunk.
- The Radio B counterpart starts at line 21601; whether the same calibration constants appear for path B must be resolved by another chunk.
- The symbolic meaning of RF registers `0x033`, `0x03F`, and `0x0EE` is not defined in this file. It requires Realtek RF documentation or inference from RFK code and adjacent table chunks.
