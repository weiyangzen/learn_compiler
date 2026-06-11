# Research: sources/bpf-next/drivers/net/dsa/mt7530-mdio.c

Source group: `group-002369-0498a7fdb3b4`
Grouped report: `Docs/researches/groups/group-002369-0498a7fdb3b4_research.md`

## `sources/bpf-next/drivers/net/dsa/mt7530-mdio.c`
- Purpose: MDIO-bus transport frontend for the MediaTek/Airoha switch family. It creates a regmap over MDIO paging semantics, performs device/resource discovery, and hands control to the common `mt7530.c` core.
- Important symbols: `mt7530_regmap_{read,write}()` translate 32-bit switch registers into MDIO page/register accesses; `mt7531_create_sgmii()` allocates per-port regmaps and Lynxi PCS instances for MT7531 SGMII ports; `mt7530_probe()` sets reset/power resources, initializes regmap, and registers the DSA switch.
- Dependencies: common definitions from `mt7530.h`, Linux MDIO/regmap/reset/regulator APIs, OF match data (`mt753x_table`), and `mtk_pcs_lynxi_*` PCS support.
- Integration role: one of two transport-specific entry points for the same switch core; it populates `struct mt7530_priv` with MDIO-specific resources and optional SGMII PCS creation.
- Risks: `mt7530_remove()` unconditionally calls `regulator_disable()` on `core_pwr` and `io_pwr` even though only MT7530 acquires them in probe; cleanup assumes null-safety from external APIs. PCS destroy calls also happen unconditionally for ports 5/6.
- Study notes: separate the file into three concerns: regmap transport encoding, SGMII PCS construction, and probe/remove/shutdown lifecycle. The common core logic lives elsewhere.
