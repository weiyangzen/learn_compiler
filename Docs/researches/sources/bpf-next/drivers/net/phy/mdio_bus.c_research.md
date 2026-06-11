# Research: sources/bpf-next/drivers/net/phy/mdio_bus.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mdio_bus.c`
- Purpose: core MDIO read/write/modify helpers for Clause 22 and Clause 45 transactions, plus per-address bus statistics accounting and exported convenience wrappers.
- Important symbols/config: `__mdiobus_read/write`, `__mdiobus_c45_read/write`, `__mdiobus_modify_changed`, `mdiobus_*_nested`, `mdiobus_*_modify[_changed]`, and `mdiobus_stats_acct()` which updates per-address `transfers/errors/reads/writes` under `u64_stats`.
- Dependencies: `struct mii_bus` callbacks (`read`, `write`, `read_c45`, `write_c45`), `trace/events/mdio.h` tracing, mutex-protected `bus->mdio_lock`, and kernel seqcount/u64_stats helpers.
- Integration role: shared low-level access layer for all PHY/MDIO drivers. Exported symbols are the standardized path upper phylib and drivers use to serialize accesses and gather statistics.
- Risks: unlocked `__mdiobus_*` variants require caller-held lock and must not run in interrupt context. Address bounds only check `addr >= PHY_MAX_ADDR`; callers still control semantics for devad/regnum. Stats are per-address only, not per-register.
- Study notes: distinction is simple but important: `__*` assumes lock held, plain helpers lock internally, `*_nested` avoids lockdep false positives for recursive bus use, and `*_modify_changed` returns change/no-change for restart logic.
