# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.h`
Purpose: declarations and lengths for the static initialization tables.

Important symbols/configuration:
- Length macros for PHY, PHY-PG, RADIOA, MAC, and AGC arrays.
- `extern` declarations for arrays defined in `table.c`.

Dependencies:
- Used by `phy.c` and `rf.c`.

Integration role:
- Provides compile-time table size contracts for the replay loops.

Risks:
- Length constants must stay synchronized with `table.c`; there is no automatic bounds check.

Study notes:
- Straightforward reference header.
