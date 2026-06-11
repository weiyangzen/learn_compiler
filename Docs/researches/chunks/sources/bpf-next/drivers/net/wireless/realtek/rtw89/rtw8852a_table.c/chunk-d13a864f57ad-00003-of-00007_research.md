## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is almost entirely table-driven RF/PHY programming data for the RTW8852A device. It ends one large anonymous-in-chunk `struct rtw89_reg2_def` array and begins `static const struct rtw89_reg2_def rtw89_8852a_phy_radiob_regs[]`, so this file segment is a firmware-like register script rather than executable control flow.

Important visible symbols and configuration:
- `rtw89_8852a_phy_radiob_regs[]` is a `static const struct rtw89_reg2_def` table.
- Entries are register/value pairs, but many values are clearly script/control opcodes rather than plain MMIO writes.
- Repeated selectors such as `0x80010000`, `0x90010001`, `0x90020001`, `0x90250001`, `0x90360002`, `0xA0000000`, `0xB0000000` partition writes per RF path / chain / bank.
- Repeated micro-sequences use `0x033`, `0x03E`, `0x03F`, `0x0ED`, `0x0EE`, `0x0EF`, suggesting indexed table writes with page/bank switching.
- Visible calibration/config blocks include dense value sweeps like `0x000039EF`, `0x000001FF`, `0x000000FB`, `0x00077A7C`, `0x00000427`, and per-path overrides around regs `0x051`-`0x054`, `0x060`-`0x066`, `0x0CC`, `0x0ED`.

Dependencies and integration role:
- Hard dependency on `struct rtw89_reg2_def` and on some interpreter/writer elsewhere in the driver that understands these pseudo-register opcodes.
- By naming and shape, `rtw89_8852a_phy_radiob_regs[]` appears to be the Radio-B initialization/programming table used during PHY/RF bring-up for the 8852A.
- The preceding table tail shows the same pattern, so this source file likely centralizes multiple static hardware tables consumed by init/calibration paths rather than runtime logic.

Risks:
- Extremely brittle data: a single hex change can silently alter RF behavior, gain tables, calibration flow, or path-specific tuning.
- The selector-heavy format is hard to diff and easy to mis-edit because semantic meaning is encoded positionally.
- Partial asymmetries matter: some paths deliberately use different values (`0x9026*`, `0x9033*`-`0x9036*` often diverge), so “cleanup” deduplication would be risky.
- Without the interpreter code, it is not safe to assume every first field is a literal hardware register.

Study notes:
- Read this as a command stream, not a normal register map.
- Track recurring phases: bank select (`0x0EF`/`0x0ED`), index select (`0x033`), indexed data (`0x03E`/`0x03F`), then per-path replication blocks.
- The transition into `rtw89_8852a_phy_radiob_regs[]` is a useful boundary: earlier content looks like one completed RF/PHY table; the new symbol starts a distinct Radio-B script.
- To understand meaning, the next file(s) to inspect would be the code that consumes `rtw89_reg2_def` tables and any enum/macros defining these high-bit selector values.
