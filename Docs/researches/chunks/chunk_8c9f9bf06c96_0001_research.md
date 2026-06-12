# Chunk Research: chunk_8c9f9bf06c96_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 1-8206

## Scope

This chunk is the opening slice of the Realtek RTW89 RTL8852A PHY table source. It includes the file license and includes, then defines all of `rtw89_8852a_phy_bb_regs[]` and the first part of `rtw89_8852a_phy_radioa_regs[]`.

The content is data-only C: no functions are defined here. The arrays are static `struct rtw89_reg2_def` register/data scripts consumed later through exported `struct rtw89_phy_table` wrappers near the end of the full source file. In this requested range the visible table payload has 10,748 `{ addr, data }` entry literals: 1,267 in the complete BB table and 9,481 in the visible RF path-A prefix.

## APIs And Data Defined

- `rtw89_8852a_phy_bb_regs[]` starts at line 9 and ends at line 1211. It is a static register script for RTL8852A baseband initialization.
- `rtw89_8852a_phy_radioa_regs[]` starts at line 1213 and continues beyond this chunk. The visible part is the beginning of the RF path-A initialization script.
- The file includes `phy.h`, `reg.h`, and `rtw8852a_table.h`. `rtw8852a_table.h` exposes the public table objects declared later in this same source file, not the static arrays directly.
- The entry type is `struct rtw89_reg2_def`, a two-field `{ u32 addr; u32 data; }` pair.
- The public consumers are the full-file table wrappers `rtw89_8852a_phy_bb_table` and `rtw89_8852a_phy_radioa_table`, which are outside this chunk but wrap these arrays with `ARRAY_SIZE()` and an RF path selector.

The BB table programs a broad set of baseband and PHY/AFE-like registers, including common control pages near `0x700`, `0xcxx`, path-specific paired ranges such as `0x12xx`/`0x32xx`, and many higher BB blocks in the `0x2xxx`, `0x4xxx`, `0x58xx`, and `0x78xx` ranges. Repeated paired writes to `0x586x` and `0x786x` indicate path A/path B mirrored baseband setup within one BB init script.

The RF path-A table uses small RF register addresses such as `0x00`, `0x01`, `0x02`, `0x03`, `0x18`, `0x33`, `0x3f`, `0x5f`, `0x60`, `0x61`, and many related RF pages. It begins with a larger header set for RFE/CV selection and then emits many conditional blocks for different package/configuration targets.

## Control Flow

There is no local runtime control flow in this source chunk. Control is encoded as data and interpreted by `rtw89_phy_init_reg()` in `phy.c`.

The relevant consuming flow is:

1. `rtw8852a.c` installs `&rtw89_8852a_phy_bb_table` as `chip->bb_table` and `&rtw89_8852a_phy_radioa_table` as `chip->rf_table[RF_PATH_A]`.
2. `rtw89_phy_init_bb_reg()` chooses the firmware-provided BB table if present, otherwise this chip table, and calls `rtw89_phy_init_reg(..., rtw89_phy_config_bb_reg, NULL)`.
3. `rtw89_phy_init_rf_reg()` chooses each RF table, including path A, and calls `rtw89_phy_init_reg()` with either `rtw89_phy_config_rf_reg`, a table-specific config hook, or `rtw89_phy_config_rf_reg_noio`.
4. `rtw89_phy_init_reg()` scans leading headline entries whose high nibble is `0xf`, selects a target by `rfe_type` and chip cut/CV, then walks the remaining entries.
5. Entries whose high nibble is `0x8`, `0x9`, `0xa`, `0xb`, or `0x4` are interpreted as conditional branch/check/end markers. Other entries are dispatched as real BB or RF writes when the current condition matches.

Delay pseudo-addresses are handled by the writer callbacks. For BB writes, `0xfe`/`0xfd`/`0xfc` cause millisecond delays and `0xfb`/`0xfa`/`0xf9` cause microsecond delays. RF config handles the same delay addresses before writing with a full RF mask. The visible RF path-A data uses conditional markers densely; changing their order changes which register writes are applied for a given RFE/CV target.

## State And Data Effects

- This chunk itself has no mutable C state. It contributes read-only static data to the driver image.
- When consumed, BB entries write 32-bit PHY/baseband registers through `rtw89_phy_write32()`. In DBCC mode, the same BB table can be replayed for `RTW89_PHY_1` with address offsets supplied by `rtw89_phy0_phy1_offset()`.
- RF entries write RF path-A registers through `rtw89_write_rf()` and are also packed into `rtw89_fw_h2c_rf_reg_info` pages so firmware can receive the RF register configuration.
- Conditional table headers and branches depend on runtime state: `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv`, and for some newer chips `rtwdev->hal.acv`. For RTL8852A RF init the normal CV path is used.
- The BB table affects baseband reset readiness, PHY path configuration, digital/analog front-end setup, AGC/training-related tables, path-mirrored settings, and channel/RFE-specific default behavior.
- The RF path-A prefix affects radio path A power, gain, synthesizer, calibration, band/channel/package-specific RF register defaults, and firmware-side RF state used after init.

## Dependencies

- `sources/linux/drivers/net/wireless/realtek/rtw89/core.h` defines `struct rtw89_reg2_def` and `struct rtw89_phy_table`.
- `sources/linux/drivers/net/wireless/realtek/rtw89/phy.h` defines the table control encoding: headline extraction, condition extraction, branch marker nibbles, and delay/control conventions.
- `sources/linux/drivers/net/wireless/realtek/rtw89/phy.c` provides `rtw89_phy_init_reg()`, `rtw89_phy_init_bb_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_config_bb_reg()`, and RF config callbacks that interpret these arrays.
- `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a.c` wires the final public table objects into the RTL8852A `rtw89_chip_info`.
- `sources/linux/drivers/net/wireless/realtek/rtw89/reg.h` supplies symbolic register names used by consumer code and related hardware definitions, although this chunk itself uses literal generated addresses.
- Runtime behavior also depends on firmware element override tables in `rtwdev->fw.elm_info`; if firmware provides a replacement BB or RF table, this static table may be bypassed.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. These are vendor hardware initialization constants; a one-bit change can silently misprogram RF/baseband hardware.
- Entry order is semantically significant. Later writes can intentionally override earlier writes, delays must remain in sequence, and condition markers only control following entries in parser order.
- The leading `0xf...` headline entries must stay contiguous at the start of each table. `rtw89_phy_sel_headline()` stops scanning at the first non-headline entry.
- Conditional marker entries such as `0x80010000`, `0x90010001`, `0x40000000`, `0xA0000000`, and `0xB0000000` are not normal registers. Treating them as MMIO/RF addresses outside the table parser would be wrong.
- Some physical source lines contain two table entries, commonly a branch marker followed by `{0x40000000, 0x00000000}`. Tools that count one entry per line will undercount and may split condition/check pairs incorrectly.
- RF register addresses below `0x100` have special handling for RF-v1 chips in no-I/O mode; although RTL8852A uses these as normal path-A RF writes, shared parser changes can affect this table.
- The chunk boundary at line 8206 cuts between a condition marker for target `0x90350001` and the associated RF register write at line 8207. Chunk-local syntax and branch-block analysis are therefore incomplete at the end.

## Unresolved Cross-Chunk References

- The rest of `rtw89_8852a_phy_radioa_regs[]` continues after line 8206 and closes much later at line 21600. This chunk cannot determine the full path-A RF table size or all branch block closures.
- The visible final condition marker at line 8206 selects a case whose actual `0x03f` write starts outside this chunk.
- `rtw89_8852a_phy_radiob_regs[]`, `rtw89_8852a_phy_nctl_regs[]`, TX power tables, and the public `rtw89_phy_table` wrapper definitions are outside this requested range.
- The full meaning of individual register values depends on RTL8852A hardware documentation and driver register definitions not present in this generated table.
- Firmware override behavior via `rtwdev->fw.elm_info` is outside this chunk, so whether these static tables are used on a given runtime system cannot be proven from this file slice alone.
