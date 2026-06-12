# Chunk Research: chunk_d110ab69df78_0003

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 15453-22870

## Scope

This chunk is a data-only slice of the RTL8852A PHY RF register tables. It begins mid-stream inside `rtw89_8852a_phy_radioa_regs[]`, reaches the end of that RF path A table at line 21599, starts `rtw89_8852a_phy_radiob_regs[]` at line 21601, and continues into an early portion of the RF path B table through line 22870. There are no C functions, branches, loops, or local variables declared in this range; the executable behavior is encoded as ordered `struct rtw89_reg2_def` entries.

## APIs and Data Structures

The visible entries are all two-field register definitions:

- `struct rtw89_reg2_def { u32 addr; u32 data; }` from `core.h`.
- RF tables are exported later through `struct rtw89_phy_table`, where `.regs` points at the static array, `.n_regs` is `ARRAY_SIZE(...)`, and `.rf_path` selects `RF_PATH_A` or `RF_PATH_B`.
- The two affected arrays are `rtw89_8852a_phy_radioa_regs[]` and `rtw89_8852a_phy_radiob_regs[]`.
- `rtw8852a.c` wires these tables into chip metadata as `chip->rf_table[RF_PATH_A]` and `chip->rf_table[RF_PATH_B]`.

No callable API is defined by this chunk directly. Its public surface is indirect: the table objects are consumed by `rtw89_phy_init_rf_reg()`, which selects the chip RF table for each RF path and passes it to `rtw89_phy_init_reg()`.

## Encoded Control Flow

The table is interpreted by the generic PHY loader rather than by code in this file. `rtw89_phy_init_reg()` scans any initial `0xF...` headline entries, chooses the best target for current `rfe_type` and chip cut/version, then walks the rest of the array. The high nibble of `addr` is used as a condition opcode:

- `0x8...` starts an `if` branch for a target.
- `0x9...` starts an `elif` branch.
- `0xA0000000` is the `else` branch.
- `0xB0000000` ends the branch group.
- `0x40000000` is the condition check marker.
- Ordinary low RF addresses, such as `0x03F`, `0x033`, `0x087`, `0x005`, `0x0ED`, and `0x03E`, are applied only when the active branch matches.

The repeated pattern is:

1. One branch target entry such as `{0x80010000, 0x00000000}` or `{0x90360002, 0x00000000}`.
2. A `{0x40000000, 0x00000000}` check entry.
3. One or more RF register writes.
4. Optional `else` and branch-end markers.

For normal RF config on RTL8852A, the table uses the default `rtw89_phy_config_rf_reg()` callback because the table definition does not override `.config`. That callback writes `reg->data` to `reg->addr` on the active RF path using `rtw89_write_rf()`, and it also stores non-delay writes for possible firmware H2C RF configuration batching. Delay pseudo-registers `0xfe` through `0xf9` are recognized by the callback, though this chunk primarily shows real RF registers and conditional markers.

## State and Register Content

The chunk contains generated RF programming state for path A and the beginning of path B:

- Lines 15453-21599 continue and finish `rtw89_8852a_phy_radioa_regs[]`.
- Lines 21601-22870 start `rtw89_8852a_phy_radiob_regs[]`.
- Path B begins with 21 `0xF...` headline entries mapping RFE/CV targets to table indexes, then enters conditional RF writes at line 21623.
- The sampled/generated pattern count in this line window is about 10,555 register-pair literals, including 21 headline entries, 3,440 branch/condition-address entries, 3,140 `{0x40000000, 0x00000000}` check markers, and 3,188 writes to RF register `0x03F`.

Within path A, this chunk is dominated by repeated conditional writes to RF registers `0x03F` and `0x033`. The `0x033` writes appear to select table/subtable indexes, while `0x03F` carries associated RF calibration/gain-like values. Common value families visible in the path A section include `0x000008xx`, `0x000039xx`, `0x000019xx`, `0x000009xx`, `0x000001xx`, and `0x000000xx`, with per-target deltas for targets such as `0x9025...`, `0x9026...`, `0x9032...`, and `0x9036...`.

At the end of path A, lines 21580-21598 close a conditional group with writes to RF register `0x087`, then write `{0x002, 0x00000000}` and `{0x067, 0x00000056}` before the array terminator.

Path B starts similarly to path A but with path-B-specific initial values:

- Lines 21602-21622 define RFE/CV headlines from `0xF0010000` through `0xF0360002`.
- Lines 21623-21670 initialize RF register `0x005` conditionally, using `0x00000001` for the first branch and `0x00000000` for many later branches.
- Around lines 22000-22053, conditional writes set `0x0A5` and `0x0ED`, with branch-specific nonzero values such as `0x000B0000` and `0x00008000`.
- Lines 22054-22120 switch to a dense sequence of direct RF register programming involving `0x033`, `0x03E`, `0x03F`, `0x03D`, `0x0ED`, `0x018`, and `0x002`.
- Lines 22840-22870 are inside another repeated conditional block for `0x033`/`0x03F` values and continue beyond the chunk boundary.

## Dependencies

This chunk depends on the PHY table interpreter and RF write path outside the chunk:

- `phy.h` defines `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, branch opcode values, and `PHY_COND_DONT_CARE`.
- `phy.c` implements `rtw89_phy_sel_headline()`, `rtw89_phy_init_reg()`, `rtw89_phy_config_rf_reg()`, and the firmware RF-reg H2C store path.
- `core.h` defines `struct rtw89_reg2_def` and `struct rtw89_phy_table`.
- `rtw8852a_table.h` declares the exported table objects.
- `rtw8852a.c` attaches `rtw89_8852a_phy_radioa_table` and `rtw89_8852a_phy_radiob_table` to the RTL8852A chip descriptor.

The table semantics also depend on runtime hardware state: `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv` or `rtwdev->hal.acv`, the chip RF path count, and whether initialization is running in `noio` mode.

## Risks

The main risks are data integrity and control-marker correctness:

- The chunk starts mid-conditional group and ends mid-conditional group, so local validation cannot prove branch nesting balance for the full arrays.
- A single incorrect high-nibble marker can change loader control flow, causing an RF register write to be skipped, applied to the wrong RFE/CV package, or triggering `failed to load CR` handling on an unmatched `else`.
- A wrong `0xF...` headline at the start of path B would select the wrong conditional target for the whole RF path.
- The high repetition makes copy/paste or generator drift hard to detect in review; nearby branches often differ by one bit or one small value.
- Since table entries are `static const`, there is no runtime range checking for RF address validity beyond what the common loader implies.
- Path A and path B are loaded separately but share the same interpreter; mistaken table boundaries would misassign path-specific RF state.

## Unresolved Cross-Chunk References

- The declaration and early content of `rtw89_8852a_phy_radioa_regs[]` are before this chunk, including the path A headline table and earlier RF programming groups.
- The final table wrapper for `rtw89_8852a_phy_radioa_table` is after this chunk at the end of the file.
- The rest of `rtw89_8852a_phy_radiob_regs[]` continues after line 22870 and is required to understand whether the branch group at the chunk end closes correctly.
- The generic loader in `phy.c` determines all actual control flow and error handling; this chunk alone contains only the data consumed by that loader.
- Hardware meaning for individual RF addresses such as `0x03F`, `0x033`, `0x087`, `0x005`, `0x0ED`, and `0x0A5` is not documented in this chunk and must be inferred from Realtek RF specs, generator inputs, or other table chunks.
