# Research: sources/bpf-next/drivers/net/dsa/mt7530-mmio.c

Source group: `group-002369-0498a7fdb3b4`
Grouped report: `Docs/researches/groups/group-002369-0498a7fdb3b4_research.md`

## `sources/bpf-next/drivers/net/dsa/mt7530-mmio.c`
- Purpose: MMIO/platform-driver transport frontend for MT7988 and Airoha switch instances, as opposed to the MDIO-connected frontend above.
- Important symbols: OF match table for `"airoha,an7583-switch"`, `"airoha,en7581-switch"`, `"mediatek,mt7988-switch"`; `sw_regmap_config`; `mt7988_probe()` which allocates `mt7530_priv`, gets reset control, maps registers, creates an MMIO regmap, and registers the DSA switch.
- Dependencies: `mt7530.h`, platform-device and regmap MMIO APIs, shared `mt7530_probe_common()` / `mt7530_remove_common()`.
- Integration role: thin bus wrapper that reuses the common DSA switch implementation with `priv->bus = NULL`, which changes behavior in the core (notably locking and stats polling decisions).
- Risks: very little local validation beyond resource presence; all variant-specific behavior is deferred to shared setup logic, so failures will usually surface later in `mt7530.c`.
- Study notes: contrast with `mt7530-mdio.c` to see what the core expects from each transport: MDIO frontends provide a `bus` and indirect register mapping, MMIO frontends provide only a reset line and regmap.
