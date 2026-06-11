# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables.c

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables.c`
- Purpose: defines static PHY lookup tables used by legacy/G-PHY algorithms and provides accessors for OFDM/G tables in hardware memory.
- Important symbols/configuration: exported constant arrays like `b43_tab_rotor`, `b43_tab_retard`, `b43_tab_finefreqa/g`, noise tables, sigma-square tables, and RSSI AGC tables; `assert_sizes()` uses `BUILD_BUG_ON` to pin array lengths to the constants in `tables.h`.
- Dependencies: `b43.h`, `tables.h`, `phy_g.h`; MMIO/PHY helpers `b43_phy_read/write`; `struct b43_phy_g` fields `ofdmtab_addr` and `ofdmtab_addr_direction`.
- Integration role: the arrays are calibration/data assets consumed elsewhere in the PHY code. The read/write helpers implement cached addressing for the OFDM table interface: they only rewrite `B43_PHY_OTABLECTL` when direction or sequential address state changes. `b43_gtab_read/write()` are simpler direct helpers for G-tables.
- Risks: the `assert_sizes()` call in `b43_ofdmtab_read16()` is after `return`, so compile-time assertions depend on the compiler still parsing the dead code. Kernel `BUILD_BUG_ON` usually does, but this is stylistically brittle. The cached-address optimization assumes no concurrent external mutation of `gphy->ofdmtab_addr*`.
- Study notes: the constant tables are data, not algorithms. The more interesting logic is the address-direction cache, which reduces PHY register traffic when reading/writing sequential table entries.
