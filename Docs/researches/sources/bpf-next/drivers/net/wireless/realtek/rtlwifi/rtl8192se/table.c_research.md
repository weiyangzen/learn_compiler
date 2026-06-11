# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/table.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/table.c`
Purpose: compiled-in initialization tables for RTL8192SE MAC/BB/RF/AGC programming.

Important symbols/configuration:
- `rtl8192sephy_reg_2t2rarray` is the main PHY/BB register bootstrap script.
- `rtl8192sephy_changeto_1t1rarray` and `rtl8192sephy_changeto_1t2rarray` apply antenna-path topology changes.
- `rtl8192sephy_reg_array_pg` looks like per-group TX power programming data.
- `rtl8192seradioa_1t_array`, `rtl8192seradiob_array`, `rtl8192seradiob_gm_array` are RF register write sequences.
- `rtl8192semac_2t_array` and `rtl8192seagctab_array` provide MAC defaults and AGC curve data.

Dependencies: only includes `table.h`; consumers elsewhere interpret these arrays.

Integration role: data-driven hardware bring-up. PHY/RF init code can replay these tables instead of hardcoding many individual writes.

Risks:
- Pure magic-number blobs with no inline schema; correctness depends on matching parser logic and exact chip revision.
- A single wrong word changes hardware state silently.
- Table names imply topology/chip assumptions not enforced by types.

Study notes: pair each array with the function that replays it; register addresses align with `reg.h` constants, which helps decode notable entries.
