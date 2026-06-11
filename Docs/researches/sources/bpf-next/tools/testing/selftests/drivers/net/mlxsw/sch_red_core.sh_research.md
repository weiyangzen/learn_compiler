# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_core.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_core.sh`
- Purpose: shared core for RED/ECN/WRED selftests, building a multi-bridge topology that forces backlog on `$swp3` and then measuring queue backlog, marks, drops, and qevents.
- Key symbols/config: topology setup in `host_create`/`switch_create`; measurement helpers like `get_qdisc_backlog`, `get_nmarked`, `build_backlog`, `check_marking`; test primitives `do_ecn_test`, `do_red_test`, `do_mc_backlog_test`, `do_mark_test`, `do_drop_test`; qevent rule installers for mirror/trap are visible.
- Dependencies / study notes / risks: sources `lib.sh`, `devlink_lib.sh`, `mlxsw_lib.sh`; relies on `MZ`, TCP/UDP traffic helpers, `busywait`, qdisc stats, ethtool stats, and devlink pool sizing. The prompt shows only a partial file ending around `qevent_rule_install_trap_fwd`, so only visible helper coverage should be trusted.
