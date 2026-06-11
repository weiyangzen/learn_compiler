# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/debugfs.h

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/debugfs.h`
- Purpose: declarations and small type definitions for the debugfs subsystem.
- Important symbols: `CC_CONFIG_GEN_EXT()`, `CC_CONFIG_GEN0_EXT0`, `BNXT_RE_CC_PARAM_GEN0`, `struct bnxt_re_cc_param`, `struct bnxt_re_dbg_cc_config_params`, CQ coalescing enum/types, and add/remove/register/unregister APIs.
- Dependencies: uses `struct bnxt_re_dev` and `struct bnxt_re_qp` from other headers.
- Integration role: defines the per-file private-data shapes passed into debugfs callbacks in `debugfs.c`.
- Risks: `BNXT_RE_CC_PARAM_GEN0` must stay in sync with the `bnxt_re_cc_gen0_name[]` table and the mapping switches in `debugfs.c`.
- Study notes: the file shows two debugfs feature families: congestion control (`cc_config`) and CQ coalescing (`cq_coal_cfg`).
