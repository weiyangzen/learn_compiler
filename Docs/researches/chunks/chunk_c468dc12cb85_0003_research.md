# Chunk Research: chunk_c468dc12cb85_0003

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 17860-26921

## Scope

This chunk is a middle slice of the `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]` initializer. The array itself begins before this chunk at line 16715 and ends after this chunk before `rtw89_8852c_phy_nctl_regs[]` at line 29593. This range therefore defines no standalone C symbol, but it contributes a large set of RF register-table entries for RTL8852C radio path B.

The visible content is data-only: register/address and value pairs plus encoded PHY table flow-control directives. There are no functions, local variables, loops, conditionals in C syntax, or direct calls in the requested range. The runtime behavior comes from the shared rtw89 PHY table interpreter.

## APIs And Data

- The entries are `struct rtw89_reg2_def` tuples consumed as part of `rtw89_8852c_phy_radiob_regs[]`.
- The enclosing array is exported to the rest of the driver through `rtw89_8852c_phy_radiob_table`, which uses `.regs = rtw89_8852c_phy_radiob_regs`, `.rf_path = RF_PATH_B`, and `.config = rtw89_phy_config_rf_reg_v1`.
- The main real RF register addresses visible in this chunk are `0x030`, `0x033`, `0x03E`, `0x03F`, `0x0EF`, and extended address `0x10030`. The most frequent writes are to `0x10030` and `0x03F`.
- The range contains about 10,767 tuple literals. By encoded high-nibble class, roughly 7,201 are ordinary register tuples, 1,705 are `PHY_COND_CHECK` markers, 78 are branch-if markers, 1,627 are branch-elif markers, 78 are branch-else markers, and 78 are branch-end markers.
- The repeated directive targets include `0x80010000`, `0x90010001`, `0x90020000`, `0x90020001`, `0x90030001`, `0x90040001`, `0x90050001`, `0x90070001`, `0x90150001`, `0x90160001`, `0x90320000`, `0x90320001`, `0x90330000`, `0x90330001`, `0x90340000`, `0x90340001`, `0x90350000`, `0x90350001`, `0x90360000`, `0x90360001`, `0x903F0001`, `0x90400001`, `0xA0000000`, and `0xB0000000`.

## Control Flow

There is no native C control flow in the chunk. The apparent control flow is encoded in the high nibble of the tuple `addr` field and interpreted by `rtw89_phy_init_reg()`.

The relevant shared flow is:

1. `rtw89_phy_init_rf_reg()` selects the RF table for each path, using firmware-provided tables when present or the chip static table otherwise.
2. For path B on RTL8852C, the selected static table is `rtw89_8852c_phy_radiob_table`.
3. `rtw89_phy_init_reg()` first selects a package/headline target from table entries preceding this chunk, based on `rtwdev->efuse.rfe_type` and chip cut/version state.
4. It then walks the table and interprets encoded directives: `0x8...` branch-if, `0x9...` branch-elif, `0x4...` check, `0xA...` else, and `0xB...` end.
5. If the current branch target matches the selected headline target, ordinary tuples are applied through `rtw89_phy_config_rf_reg_v1()`.

Within this chunk, the common pattern is a branch directive such as `{0x90070001, 0}` followed by `{0x40000000, 0}` and then one or more RF writes. That means the following RF writes are conditionally active only for the matching package/RFE/CV target. Each block is closed by `{0xA0000000, 0}` else and `{0xB0000000, 0}` end directives.

## State And Side Effects

- When applied with normal I/O, ordinary entries write RF path B registers through `rtw89_write_rf()` via the `rtw89_phy_config_rf_reg_v1()` callback.
- Entries with addresses below `0x100` are direct RF register writes and are not stored into the RF H2C cache by `rtw89_phy_config_rf_reg_v1()`.
- Extended RF addresses such as `0x10030` are both written and stored into `struct rtw89_fw_h2c_rf_reg_info` for later firmware H2C programming.
- The table mutates hardware RF state, not normal C state in this source file. The visible register programming appears to configure path-B gain/index tables, RF page/index selections, and calibration or lookup-table payloads through repeated indexed writes.
- The repeated `0x033` followed by `0x03E`/`0x03F` sequences select an RF sub-index and write associated values. The long `0x10030` runs appear to stream many packed table values into an extended RF register window.

## Dependencies

- `struct rtw89_reg2_def` and `struct rtw89_phy_table` are declared in `core.h`.
- PHY branch encoding helpers and constants such as `get_phy_cond()`, `get_phy_target()`, `PHY_COND_BRANCH_IF`, `PHY_COND_CHECK`, `PHY_COND_BRANCH_ELSE`, and `PHY_COND_BRANCH_END` are declared in `phy.h`.
- Runtime parsing and application depend on `rtw89_phy_init_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_config_rf_reg_v1()`, and the chip's RF read/write operations.
- Firmware table override support in `fw.c` can replace this static RF table with a firmware element for radio B, so this chunk is the static fallback/compiled-in configuration.
- Correct behavior depends on the headline entries before this chunk because those entries determine which conditional target is selected for this chunk's branch/check blocks.

## Risks

- The chunk starts in the middle of a conditional block. Any automated extraction or review that ignores preceding lines can misinterpret the first visible `0x030` writes as unconditional.
- The chunk ends in the middle of another branch block at `{0x03F, 0x00000003}`; the rest of that block continues after line 26921.
- A single malformed directive, missing check marker, or misplaced branch/end marker can silently cause the interpreter to skip intended RF writes or apply writes for the wrong RFE/CV target.
- The table is highly repetitive and opaque. Small copy/paste errors in register values such as `0x03F` payloads or `0x10030` streams are hard to detect by review and can affect RF calibration, gain, or band behavior only on specific package targets.
- Extended-address writes are cached for firmware H2C transfer. If the selected branch contains too many extended entries, the shared H2C RF page limit (`RTW89_H2C_RF_PAGE_NUM * RTW89_H2C_RF_PAGE_SIZE`) is the relevant overflow risk, though the limit is enforced outside this chunk.

## Unresolved Cross-Chunk References

- The symbol declaration and initial headline entries for `rtw89_8852c_phy_radiob_regs[]` are before line 17860.
- The branch block active at the start of this chunk begins before line 17860.
- The branch block active at the end of this chunk continues after line 26921.
- The closing brace of `rtw89_8852c_phy_radiob_regs[]`, the following `rtw89_8852c_phy_nctl_regs[]`, and the `rtw89_8852c_phy_radiob_table` wrapper are outside the requested range.
- Hardware meaning for individual RF fields such as `0x030`, `0x033`, `0x03E`, `0x03F`, and `0x10030` is not decoded in this source file; it depends on RTL8852C RF register documentation and other RF calibration code.
