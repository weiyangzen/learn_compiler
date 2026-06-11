# Research: sources/bpf-next/drivers/crypto/caam/debugfs.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/debugfs.c`
- Purpose: exports controller and optional QI runtime counters/state through debugfs.
- Important symbols: `caam_debugfs_u32_get()`/`caam_debugfs_u64_get()` apply CAAM endianness conversion before exposing register-backed values. `caam_debugfs_init()` creates `ctl/` entries for request/byte counters, fault registers, and raw key blobs. Under QI builds, `times_congested` and `caam_debugfs_qi_congested()` track congestion events.
- Dependencies: debugfs, CAAM register layout, `caam32_to_cpu`/`caam64_to_cpu`, and `caam_drv_private` fields for key blob wrappers.
- Integration role: called from controller probe after debugfs root creation; optional QI init adds `qi_congested` under the controller debugfs node.
- Risks: on systems without OP-TEE protection it exposes KEK/TKEK/TDSK contents through debugfs blobs, which is intentional for non-secure debugging but security-sensitive. The code assumes backing registers remain mapped and valid for debugfs lifetime.
- Study notes: debugfs output is mostly direct register plumbing, useful for runtime inspection rather than core algorithm behavior.
