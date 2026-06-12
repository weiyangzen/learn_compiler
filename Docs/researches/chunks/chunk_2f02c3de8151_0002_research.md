# Chunk Research: chunk_2f02c3de8151_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 8654-17859

## Scope

This chunk is a middle slice of the RTL8852C RF register tables. It starts inside `static const struct rtw89_reg2_def rtw89_8852c_phy_radioa_regs[]`, crosses the end of that RF path A table at line 16713, then continues into the beginning of `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]` through line 17859.

The chunk contains static initializer data only. There are no functions, loops, conditionals in C syntax, exported symbols, or local helper definitions in this range. The effective behavior comes from the table interpreter in `phy.c` and from the `rtw89_phy_table` wrappers later in this file.

## APIs And Data Defined

The visible data uses `struct rtw89_reg2_def`, whose fields are `u32 addr` and `u32 data`. In RF tables, ordinary rows are RF register writes, while high-nibble control rows encode conditional table flow.

Visible table coverage:

- Lines 8654-16713 continue and close `rtw89_8852c_phy_radioa_regs[]`. This section programs RF path A with many repeated writes to RF register `0x10030`, followed by register sequences for `0x000`, `0x002`, `0x005`, `0x018`, `0x01A`, `0x030`, `0x033`, `0x03E`, `0x03F`, `0x043`, `0x057`, `0x05A`, `0x05C`, `0x05D`, `0x05F`, `0x062`, `0x067`, `0x08F`, `0x096`, `0x097`, `0x0A3`, `0x0A6`, `0x0AD`, `0x0B9`, `0x0D3`, `0x0DA`, `0x0EB`, `0x0EE`, `0x0EF`, `0x0FE`, and `0x100EE` among others.
- Lines 16715-17859 start `rtw89_8852c_phy_radiob_regs[]`. The beginning of this path B table contains headline rows, then the same conditional branch/write pattern as path A. The chunk ends mid-table at a repeated register `0x030` sequence.
- The path B declaration at line 16715 is a new static table definition inside this chunk, but the exported wrapper `rtw89_8852c_phy_radiob_table` is outside the chunk near the end of the file.

The chunk includes table headline entries such as `0xF0010000`, `0xF0020000`, `0xF0320000`, and related values. These are not RF writes. `get_phy_headline()` treats top nibble `0xf` as headline metadata used to choose a configuration target by RFE/CV before the table body is interpreted.

The chunk also includes many conditional control entries:

- `0x80010000` and similar rows are `PHY_COND_BRANCH_IF`.
- `0x900...` rows are `PHY_COND_BRANCH_ELIF`.
- `0xA0000000` rows are `PHY_COND_BRANCH_ELSE`.
- `0xB0000000` rows are `PHY_COND_BRANCH_END`.
- `0x40000000` rows are `PHY_COND_CHECK`.

These rows create data-driven conditional blocks for hardware package/RFE/CV-specific RF settings. The branch rows are paired with ordinary register writes such as repeated `0x10030`, `0x033`, `0x03F`, and `0x030` programming payloads.

## Control Flow

There is no direct C control flow in this chunk. Runtime control flow is provided by `rtw89_phy_init_rf_reg()` and `rtw89_phy_init_reg()` in `phy.c`.

The expected consuming path is:

1. `rtw89_phy_init_rf_reg()` chooses the chip RF table for each RF path from `chip->rf_table[path]`, unless firmware elements override it.
2. For RTL8852C, `rtw8852c.c` assigns the chip RF table array to `&rtw89_8852c_phy_radiob_table` and `&rtw89_8852c_phy_radioa_table`. Those wrappers point to the static arrays partly covered by this chunk.
3. `rtw89_phy_init_reg()` first scans headline entries with `get_phy_headline() == PHY_HEADLINE_VALID` and selects the best target using `rtwdev->efuse.rfe_type` and `rtwdev->hal.cv` or `rtwdev->hal.acv`.
4. The interpreter walks the remaining rows. Branch/check/end rows update `is_matched` and `target_found`; ordinary rows are applied only while the selected target block is active.
5. For RTL8852C radio tables, the wrapper sets `.config = rtw89_phy_config_rf_reg_v1`, so ordinary rows are applied through `rtw89_write_rf(rtwdev, rf_path, reg->addr, RFREG_MASK, reg->data)`.

Delay pseudo-registers `0xf9` through `0xfe` are recognized by the non-v1 RF config path, but `rtw89_phy_config_rf_reg_v1()` writes all passed rows directly. The visible `0x0FE` row near the end of path A is therefore a normal RF register address in this v1 path, not the lowercase `0xfe` delay sentinel checked by the older config function.

## State And Data Effects

The chunk is immutable compile-time data. Its runtime effects occur when the RF init path iterates the tables:

- Writes affect RTL8852C RF path A for the first part of the chunk and RF path B for the latter part.
- The active branch target depends on `rtwdev->efuse.rfe_type` and chip cut/CV state. Only the matching conditional blocks reach `rtw89_write_rf()`.
- For addresses below `0x100`, `rtw89_phy_config_rf_reg_v1()` writes RF hardware but does not store the setting into the firmware RF H2C cache. For addresses at or above `0x100`, including the heavy `0x10030` and `0x100EE` sequences, it also stores packed RF config records through `rtw89_phy_cofig_rf_reg_store()`.
- The data likely configures RF gain, calibration, channel/band tables, and per-target analog front-end state. Names for the individual RF register fields are not present in this table file, so field semantics cannot be recovered from this chunk alone.

## Dependencies

- `rtw8852c_table.c` includes `phy.h`, `reg.h`, and `rtw8852c_table.h`.
- `struct rtw89_reg2_def` and `struct rtw89_phy_table` are declared in `core.h`.
- `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, `PHY_HEADLINE_VALID`, and the `PHY_COND_*` constants are declared in `phy.h`.
- `rtw89_phy_init_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_config_rf_reg_v1()`, and `rtw89_phy_cofig_rf_reg_store()` in `phy.c` implement table selection, branch interpretation, RF writes, and firmware-cache storage.
- The public table names are declared in `rtw8852c_table.h`; the static arrays in this chunk are exposed indirectly through `const struct rtw89_phy_table rtw89_8852c_phy_radioa_table` and `rtw89_8852c_phy_radiob_table` later in `rtw8852c_table.c`.
- `rtw8852c.c` wires the RTL8852C chip info to these tables through `.rf_table`.

## Risks And Invariants

- Numeric fidelity is the core invariant. A single changed `addr` or `data` literal can silently misprogram RF hardware.
- High-nibble control rows must remain balanced and ordered. A missing `0x40000000` check row, `0xA...` else row, or `0xB...` branch-end row can cause the interpreter to skip intended writes or apply the wrong RFE/CV block.
- The headline block at the start of each static RF table must match the target IDs used later by conditional rows. This chunk starts after the path A declaration and initial headlines, so path A target consistency cannot be verified locally.
- The chunk crosses a table boundary. Any automated processing must not assume a single array owns the entire line range.
- Path mapping is non-obvious in `rtw8852c.c`: the chip info lists `{&rtw89_8852c_phy_radiob_table, &rtw89_8852c_phy_radioa_table}`. The `rf_path` stored in each wrapper is the authoritative path selector used by the PHY init loop.
- The v1 RF config path treats uppercase table address `0x0FE` as a normal RF register write. Replacing or normalizing these values as if they were delay sentinels would be incorrect.
- Repeated generated-style blocks are intentionally similar across RFE/CV targets and RF paths. Deduplication or manual compaction would risk changing branch-local values that differ only by a few nibbles.

## Unresolved Cross-Chunk References

- Lines before 8654 contain the declaration and earlier entries of `rtw89_8852c_phy_radioa_regs[]`, including the path A headline entries used by `rtw89_phy_sel_headline()`.
- Lines after 17859 continue `rtw89_8852c_phy_radiob_regs[]`; the chunk ends mid conditional payload before the rest of path B table and its closing brace.
- The exported `rtw89_8852c_phy_radioa_table` and `rtw89_8852c_phy_radiob_table` wrapper definitions are outside this range near lines 57085-57097.
- The exact RF register field meanings are not defined in this source file. They depend on Realtek RTL8852C RF hardware documentation or generator inputs not visible in this repository slice.
- Firmware element override behavior in `rtwdev->fw.elm_info.rf_radio[path]` can replace these built-in tables at runtime; that override data is outside this chunk.
