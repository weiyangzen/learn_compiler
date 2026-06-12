# Chunk Research: chunk_7c32c66df5bd_0005

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 30642-37911

## Scope

This chunk is a middle slice of the `static const struct rtw89_reg2_def rtw89_8852a_phy_radiob_regs[]` initializer. The array begins at line 21601 and continues past this chunk until just before the `rtw89_8852a_phy_nctl_regs[]` declaration at line 42246. The requested range starts in the middle of one conditional RF register block and ends immediately before the next block begins at line 37912, so it is not syntactically standalone C.

The visible content is a dense sequence of `{ addr, data }` register pairs for RTL8852A RF path B. Most entries are writes to RF register `0x03f` under generated branch/check markers. The tail of the chunk switches to smaller calibration/control sequences touching `0x0ee`, `0x0ef`, `0x03c`, `0x03d`, `0x03e`, `0x0ec`, and `0x02f`.

## APIs And Data Defined

- The chunk contributes data to `rtw89_8852a_phy_radiob_regs[]`; it defines no function and no standalone external symbol.
- The array element type is `struct rtw89_reg2_def`, declared in `core.h` as two `u32` fields: `addr` and `data`.
- The exported wrapper is outside the chunk: `rtw89_8852a_phy_radiob_table` points at `rtw89_8852a_phy_radiob_regs`, sets `n_regs = ARRAY_SIZE(...)`, and sets `rf_path = RF_PATH_B`.
- `rtw8852a.c` installs the wrapper in the chip info as `rf_table[RF_PATH_B]`, alongside the RF path A table.
- Counting brace pairs in the requested range, this chunk contains 7,270 visible register-table entries. It includes 3,452 visible writes to RF register `0x03f`, 225 visible writes to RF register `0x033`, 23 visible writes to `0x0ec`, and repeated generated conditional markers.

## Control Flow

There is no direct C control flow in this chunk. Runtime control flow is supplied by the generic PHY table loader:

- `rtw89_phy_init_rf_reg()` iterates RF paths from `RF_PATH_A` to `chip->rf_path_num`, selects `elm_info->rf_radio[path]` if firmware element data overrides the built-in table, otherwise falls back to `chip->rf_table[path]`, and then calls `rtw89_phy_init_reg()`.
- `rtw89_phy_init_reg()` first calls `rtw89_phy_sel_headline()` to select a table headline based on `rtwdev->efuse.rfe_type` and chip cut/version (`hal.cv`, or `hal.acv` only for RTL8922D).
- During iteration, high-nibble encodings in `addr` are treated as branch-control records: `0x8...` and `0x9...` establish IF/ELIF targets, `0x4...` performs the check against the selected headline target, `0xa...` is ELSE, and `0xb...` ends the branch group.
- Only entries reached while `is_matched` is true are sent to the RF config callback.
- For this RF table, the default callback is `rtw89_phy_config_rf_reg()`, which writes normal entries with `rtw89_write_rf(rtwdev, RF_PATH_B, reg->addr, 0xfffff, reg->data)` and stores the same command into a firmware H2C RF-reg buffer.
- In `noio` mode, the callback becomes `rtw89_phy_config_rf_reg_noio()`, which skips direct RF writes and stores only eligible entries for firmware transfer. The visible chunk does not contain the delay pseudo-addresses `0xf9` through `0xfe`.

The repeated local pattern is:

- write selector register `0x033` to a channel/group-like index;
- enter one or more conditional blocks using marker addresses such as `0x80010000`, `0x90010001`, `0x90020001`, `0x90030001`, `0x90250001`, `0x90260001`, `0x90320001` through `0x90360002`, `0xa0000000`, and `0xb0000000`;
- within the selected branch, write the actual RF payload, usually to `0x03f`.

The first visible lines continue a `0x033 = 0x3a` block that began before line 30642. The last visible lines complete a branch-conditioned `0x0ec` block and then write an unconditional sequence ending with `{0x02f, 0x0002260d}` at line 37911; the next line begins a new branch-conditioned `0x0de` block outside this chunk.

## State And Data Effects

- The table is `static const`, so this source range itself mutates no state.
- When consumed, matched entries program RTL8852A RF path B hardware registers. The most common target in this range is RF register `0x03f`, with visible data values ranging from `0x00000040` to `0x000305bc`.
- The visible branch markers influence which RF settings are applied for the device's RFE/CV combination. They are not hardware writes if interpreted by `rtw89_phy_init_reg()` as control records.
- `rtw89_phy_config_rf_reg()` also mirrors applied RF writes into `struct rtw89_fw_h2c_rf_reg_info`; after each RF path is processed, `rtw89_phy_config_rf_reg_fw()` sends the accumulated pages to firmware via `rtw89_fw_h2c_rf_reg()`.
- The tail writes configure additional RF state around `0x0ee/0x0ef`, selector `0x033`, registers `0x03c/0x03d/0x03e/0x03f`, `0x0ec`, and `0x02f`. Exact hardware meanings are not documented in this file.

## Dependencies

- `rtw8852a_table.c` includes `rtw8852a_table.h`; the table wrapper is declared there for use by the chip implementation.
- `struct rtw89_reg2_def` and `struct rtw89_phy_table` are declared in `core.h`.
- Branch encoding helpers and constants are declared in `phy.h`: `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, `get_phy_cond_rfe()`, `get_phy_cond_cv()`, `PHY_COND_BRANCH_IF`, `PHY_COND_BRANCH_ELIF`, `PHY_COND_BRANCH_ELSE`, `PHY_COND_BRANCH_END`, `PHY_COND_CHECK`, and `PHY_COND_DONT_CARE`.
- Runtime consumers are in `phy.c`: `rtw89_phy_init_rf_reg()`, `rtw89_phy_init_reg()`, `rtw89_phy_sel_headline()`, `rtw89_phy_config_rf_reg()`, `rtw89_phy_config_rf_reg_noio()`, and `rtw89_phy_config_rf_reg_fw()`.
- Hardware write and firmware handoff dependencies include `rtw89_write_rf()`, `rtw89_fw_h2c_rf_reg()`, `RTW89_H2C_RF_PAGE_SIZE`, and `RTW89_H2C_RF_PAGE_NUM`.
- Chip-level wiring is in `rtw8852a.c`, where `rtw89_8852a_phy_radiob_table` is assigned to `rf_table[RF_PATH_B]`.

## Risks And Invariants

- Positional integrity is critical. The loader scans the table in order and maintains branch state across entries; adding, deleting, or reordering any control marker or RF write can change which path-B values are programmed.
- Chunk boundaries split logical blocks. The beginning depends on a preceding selector/branch context, and the next block after line 37911 is not included. This chunk must be merged with adjacent chunks to validate complete table syntax and block balance.
- Generated marker addresses look like normal `{addr,data}` pairs but are consumed as control records by `rtw89_phy_init_reg()`. Treating `0x800...`, `0x900...`, `0xa0000000`, `0xb0000000`, or `0x40000000` as ordinary RF register writes would be incorrect.
- The table has no local bounds or semantic validation. Oversized H2C storage is detected only during `rtw89_phy_config_rf_reg_fw()` after entries have been accumulated.
- RF register meanings are opaque here. Manual edits to values such as `0x03f` payloads or the tail calibration sequence could alter transmit/receive calibration, channel behavior, or regulatory-sensitive RF characteristics without compiler-visible failures.
- The built-in table can be bypassed by firmware element data (`elm_info->rf_radio[path]`), so runtime behavior may differ when firmware supplies replacement RF tables.

## Unresolved Cross-Chunk References

- The declaration and headline records of `rtw89_8852a_phy_radiob_regs[]` are before this chunk, so the exact selected `cfg_target` values cannot be derived from this range alone.
- The preceding entries for the block active at line 30642 are outside the range.
- The continuation after line 37911, including the `0x0de` block and the final closing brace of `rtw89_8852a_phy_radiob_regs[]`, is outside the range.
- The corresponding RF path A data, BB data, NCTL data, and any generated-source metadata for these constants are outside the chunk.
- The hardware documentation that maps RF registers `0x033`, `0x03f`, `0x0ec`, `0x0ee`, `0x0ef`, and `0x02f` to named RF functions is not visible in this source file.
