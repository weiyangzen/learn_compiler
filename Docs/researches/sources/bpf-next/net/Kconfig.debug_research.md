# Research: sources/bpf-next/net/Kconfig.debug

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/Kconfig.debug`
Purpose: optional debugging knobs for networking internals.

Important symbols/configuration:
- `NET_DEV_REFCNT_TRACKER` and `NET_NS_REFCNT_TRACKER` enable `REF_TRACKER`-based debugging for device/netns references.
- `DEBUG_NET` enables generic extra networking sanity checks.
- `DEBUG_NET_SMALL_RTNL` adds extra per-netns mutex coverage during RTNL conversion and selects `PROVE_LOCKING`.

Dependencies/integration:
- Depends on `DEBUG_KERNEL`, `NET`, and in some cases `STACKTRACE_SUPPORT` / `LOCK_DEBUGGING_SUPPORT`.
- Pure configuration; no direct runtime logic shown here.

Risks:
- Mainly performance and memory overhead, plus increased lock sensitivity when enabled.

Study notes:
- Relevant when studying lock-heavy code in AppleTalk and 9P transports; these options can expose latent concurrency issues.
