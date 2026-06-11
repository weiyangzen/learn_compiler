## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`

This chunk is a Realtek `rtw89` RTL8852B PHY/radio initialization table source. It contains no executable logic in the visible portion, only large `static const struct rtw89_reg2_def` arrays of register/value pairs used to program baseband and radio hardware state.

Important visible symbols:

- `rtw89_8852b_phy_bb_regs`: large baseband register table, mostly 32-bit address/value writes.
- `rtw89_8852b_phy_bb_reg_gain`: compact gain-related table with encoded addresses such as `0x1000000`, `0x1010010`, etc.
- `rtw89_8852b_phy_radioa_regs`: radio path A initialization/calibration table.
- `rtw89_8852b_phy_radiob_regs`: radio path B table begins here but is truncated in this chunk.

Dependencies are local driver headers: `phy.h`, `reg.h`, and `rtw8852b_table.h`. The only visible type dependency is `struct rtw89_reg2_def`; the arrays are `static`, so direct use must be elsewhere in this same translation unit, likely in code not present in this chunk.

Integration role: this file is firmware-adjacent hardware bring-up data for the RTL8852B wireless PHY. The ordering is significant: there are repeated writes to the same addresses, bank/page selector writes such as repeated `0x704`, mirrored path writes such as `0x58xx`/`0x78xx`, and staged ramp-like sequences to `0x586C` and `0x786C`. The radio tables also contain non-normal-looking high-bit entries such as `0xF0010000`, `0x80010000`, `0x90020000`, `0xA0000000`, `0xB0000000`, and `0x40000000`; these appear to be table-control encodings rather than plain register addresses, but their exact semantics are not visible here.

Risks: this is dense vendor calibration data with little semantic labeling. Duplicate addresses and repeated blocks should not be “deduplicated” casually because writes may depend on timing, page selection, RF path, or table interpreter state. A typo in either address or value could silently break RF init, gain calibration, regulatory behavior, or path A/B symmetry. The chunk ends mid-`rtw89_8852b_phy_radiob_regs`, so completeness, public descriptors, and array consumers are not visible.

Study notes: treat the arrays as ordered scripts, not maps. Compare path A and path B blocks structurally before editing, and preserve sentinel/control entries. For binary-size/ABI awareness, this chunk contributes large `.rodata` tables to the kernel object but exposes no visible external symbol or callable ABI in the provided portion.
