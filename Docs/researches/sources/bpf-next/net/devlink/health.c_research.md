# Research: sources/bpf-next/net/devlink/health.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/health.c`
- Purpose: implements devlink health reporters, automated dump/recovery behavior, reporter netlink ABI, and the structured formatted-message (`devlink_fmsg`) transport used for diagnostics and dumps.
- Important symbols:
  - Reporter lifecycle: `devl_health_reporter_create()/destroy()`, port variants, lookup helpers.
  - Report/recover flow: `devlink_health_report()`, `devlink_health_reporter_recover()`, `devlink_health_reporter_state_update()`, `devlink_health_reporter_recovery_done()`.
  - Dump support: `devlink_health_do_dump()`, `devlink_health_dump_clear()`, NL dump/doit handlers.
  - Formatted messages: `struct devlink_fmsg`, `devlink_fmsg_*` nest/value/pair APIs, `devlink_fmsg_snd()`, `devlink_fmsg_dumpit()`.
- Dependencies: generic netlink, tracepoints, devlink notify infrastructure, and reporter ops callbacks from drivers.
- Integration role: gives drivers a standard health-reporting contract with counters, state, automatic remediation policy, and structured diagnostic export.
- Risks/study notes:
  - Recovery policy is stateful: `graceful_period`, `burst_period`, `last_recovery_ts`, `auto_recover`, and `auto_dump` together decide whether new reports trigger recovery or are aborted.
  - Stored dumps are single-instance per reporter (`dump_fmsg`); dump retrieval defends against trampling via `dump_ts`.
  - `devlink_fmsg` enforces special rules for binary payloads (`putting_binary`); the nested-array protocol is easy to misuse.
  - This file mixes user-triggered netlink operations with autonomous report-time behavior, so state changes can originate from both paths.
