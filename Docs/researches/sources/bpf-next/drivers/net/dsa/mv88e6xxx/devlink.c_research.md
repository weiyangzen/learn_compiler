# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/devlink.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/devlink.c`
- Purpose: implements DSA/devlink exposure for mv88e6xxx switches: runtime params, resource accounting, debug regions, and fixed info reporting.
- Important symbols: `mv88e6xxx_devlink_param_get/set()` gate the `ATU_hash` parameter through `chip->info->ops->{atu_get_hash,atu_set_hash}`; `mv88e6xxx_setup_devlink_resources()` registers `ATU` plus four per-bin child resources with occupancy callbacks backed by `mv88e6xxx_g2_atu_stats_*()` and `mv88e6xxx_g1_atu_get_next()`.
- Integration: all register-facing paths take `mv88e6xxx_reg_lock()`, convert `dsa_switch`/`devlink` objects back to `mv88e6xxx_chip`, and depend on Global1/Global2 helpers plus chip capability predicates like `mv88e6xxx_has_stu()` and `mv88e6xxx_has_pvt()`.
- Risks and study notes: debug snapshots copy raw register state verbatim into allocated buffers and intentionally defer decoding to userspace; region sizes for ATU/VTU/STU are computed from chip limits, but `mv88e6xxx_region_atu_snapshot()` allocates by `mv88e6xxx_num_databases(chip)` while iterating potentially many entries per FID, so capacity assumptions deserve scrutiny.
