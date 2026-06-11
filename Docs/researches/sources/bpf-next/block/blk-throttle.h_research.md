# Research: sources/bpf-next/block/blk-throttle.h

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/blk-throttle.h`
- Defines the internal data structures behind blk-throttle: `throtl_qnode`, `throtl_service_queue`, `throtl_grp`, and the `THROTL_TG_*` state flags.
- The header documents the fairness model well: BIOs are kept separated by source so a busy child group cannot monopolize a parent’s dispatch window.
- Key helpers are `pd_to_tg()`, `blkg_to_tg()`, `blk_throtl_activated()`, `blk_should_throtl()`, and the `blk_throtl_bio()` wrapper. `blk_should_throtl()` is also where stats are conditionally charged and where `has_rules_*` fast-paths bypass the subsystem.
- Compile-time integration is via `CONFIG_BLK_DEV_THROTTLING`: disabled builds get no-op stubs, so callers can invoke the API unconditionally.
- Risks/study points: `has_rules_bps/iops` are cached subtree summaries and must stay synchronized with config updates; the header also codifies the meaning of negative carryover in `bytes_disp/io_disp`, which is important for understanding live limit changes.
