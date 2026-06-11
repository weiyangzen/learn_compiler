# Research: sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_mdio.c

Source group: `group-002378-1f63b9bfd4bc`
Grouped report: `Docs/researches/groups/group-002378-1f63b9bfd4bc_research.md`

## `sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_mdio.c`
- Purpose: MDIO transport shim for Arrow SpeedChips XRS700x DSA switches; exposes the switch register space through a `regmap` backed by MDIO indirect-access registers.
- Important symbols: `xrs700x_mdio_reg_read()` and `xrs700x_mdio_reg_write()` split a 32-bit register address across `XRS_MDIO_IBA1` and `XRS_MDIO_IBA0`, then read/write data via `XRS_MDIO_IBD`; `xrs700x_mdio_regmap_config` declares 16-bit values, 32-bit register addresses, stride 2, big-endian formatting, and `REGCACHE_NONE`.
- Dependencies: Linux MDIO/regmap/of/module APIs; register bounds depend on `XRS_VLAN()` from [sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_reg.h](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_reg.h); switch lifecycle helpers and chip-info tables come from unseen `xrs700x.h`.
- Integration role: `xrs700x_mdio_probe()` allocates switch private state, creates the regmap, stores drvdata, and calls `xrs700x_switch_register()`. `remove` and `shutdown` forward to shared switch teardown helpers. DT matching is via `arrow,xrs700{3,4}{e,f}`.
- Risks/study notes: indirect accesses do not show explicit completion polling, so correctness depends on device semantics; all failures are surfaced immediately with `dev_err()`. `max_register` is VLAN-table based, so new register ranges would need header/config updates.
