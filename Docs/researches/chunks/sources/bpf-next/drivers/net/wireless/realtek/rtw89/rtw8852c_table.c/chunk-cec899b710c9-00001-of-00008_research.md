## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is a Realtek RTW89 RTL8852C hardware table source file. It contains static register programming data used to initialize/configure PHY baseband and RF/radio behavior for the 8852C device. The file is table-heavy rather than algorithmic: behavior is encoded as ordered `{address, value}` pairs in `struct rtw89_reg2_def` arrays.

Important visible symbols:

- `rtw89_8852c_phy_bb_regs`: large baseband PHY register initialization table.
- `rtw89_8852c_phy_bb_reg_gain`: PHY gain-related table, including high encoded addresses such as `0x10000`, `0x2010000`, etc.
- `rtw89_8852c_phy_radioa_regs`: radio path A register initialization table, visible but incomplete in this chunk.
- Includes: `"phy.h"`, `"reg.h"`, and `"rtw8852c_table.h"`.
- License permits GPL-2.0 or BSD-3-Clause.

The tables use many sentinel/control-looking entries such as `0xF0FF0000`, `0xF03300FF`, `0x80ff0000`, `0x903300ff`, `0xA0000000`, `0xB0000000`, often followed by repeated register writes. These appear to gate conditional configuration blocks or table interpretation modes, but the decoding logic is not visible in this chunk, so their exact semantics should be verified in the table loader/parser before modifying them.

Integration role: this file likely supplies chip-specific register data consumed by RTW89 PHY/RF initialization code via declarations in `rtw8852c_table.h`. The ordering of entries is significant because many registers are written repeatedly with different values, and some sequences appear to select indexed pages/register banks through writes like `0x033`, `0x03E`, `0x03F`, `0x0EF`, `0x0EE`, and `0x0EB`.

Risks:

- Manual edits are high risk: a single wrong constant, skipped sentinel, or reordered write can change RF calibration, gain tables, channel behavior, or power characteristics.
- Duplicate writes are intentional-looking and should not be deduplicated mechanically.
- The table mixes ordinary register addresses with encoded/meta addresses; tooling must understand `rtw89_reg2_def` table conventions.
- This chunk ends mid-array inside `rtw89_8852c_phy_radioa_regs`, so file-level exports and remaining radio/B/C tables are not visible here.

Study notes:

- Treat this as generated or vendor-calibrated hardware data unless proven otherwise.
- Before changing values, find the consumer of `struct rtw89_reg2_def` and the meaning of the `0xF...`, `0x8...`, `0x9...`, `0xA...`, `0xB...` control entries.
- Compare with adjacent RTL8852C table files or prior revisions only with care; apparent repetition may encode band/channel/path-specific variants.
