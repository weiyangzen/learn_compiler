# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl83xx.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl83xx.c`
- Purpose: common Realtek DSA support layer for regmap locking, common probe/reset flow, user MDIO bus registration, DSA switch registration, shutdown, and minor lifecycle helpers.
- Important symbols/configuration: `rtl83xx_lock()` / `rtl83xx_unlock()` are exported regmap lock hooks; `rtl83xx_setup_user_mdio()` registers an OF-backed internal MDIO bus using chip-specific `phy_read`/`phy_write`; `rtl83xx_probe()` allocates `realtek_priv`, initializes two regmaps (`map` with locking and `map_nolock` without), handles reset GPIO/reset-controller; `rtl83xx_register_switch()` calls chip `detect()` then `dsa_register_switch()`.
- Dependencies: regmap, OF MDIO, DSA core, reset-controller/GPIO APIs, `realtek_variant` metadata from chip drivers, and `realtek_priv` layout from `realtek.h`.
- Integration role: abstracts transport-independent setup so individual chip files only provide register IO callbacks, variant metadata, and chip ops; it is the glue between SMI/MDIO front-end drivers and per-chip DSA drivers.
- Risks: `rtl83xx_setup_user_mdio()` hard-requires an `mdio` child node; `map_nolock` is only safe when callers manually serialize with `rtl83xx_lock`; reset sequencing is best-effort and logs warnings instead of hard failing after assert/deassert errors.
- Study notes: understand the dual-regmap pattern first; many Realtek chip drivers depend on it for multi-register sequences that must not self-deadlock.
