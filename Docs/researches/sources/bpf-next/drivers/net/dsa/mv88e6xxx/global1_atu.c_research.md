# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1_atu.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1_atu.c`
- Purpose: implements Address Translation Unit control: aging, hash mode, FID encoding/decoding, MAC/data register marshaling, get-next/load/purge/flush/move, and ATU violation IRQ handling.
- Important symbols: `mv88e6xxx_g1_atu_op()` hides the awkward FID field placement that changes with database count; `mv88e6xxx_g1_atu_getnext()` iterates using the current MAC cursor; `mv88e6xxx_g1_atu_prob_irq_thread_fn()` decodes violation state and updates per-port counters/traces.
- Integration: called from devlink region/resource code, switchdev/MAB handling, and IRQ setup paths; it depends on `chip->info` fields like `age_time_coeff` and `atu_move_port_mask`.
- Risks and study notes: move/remove support is capability-gated and returns `-EOPNOTSUPP` when the mask is absent; violation handling assumes `entry.state` carries `spid`, and miss handling conditionally calls `mv88e6xxx_handle_miss_violation()` only for non-standalone FIDs.
