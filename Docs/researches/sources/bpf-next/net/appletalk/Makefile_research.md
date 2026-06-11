# Research: sources/bpf-next/net/appletalk/Makefile

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/appletalk/Makefile`
Purpose: build wiring for AppleTalk sources.

Important symbols/configuration:
- `appletalk-y := aarp.o ddp.o` are the core objects.
- `atalk_proc.o` is added only with `CONFIG_PROC_FS`.
- `sysctl_net_atalk.o` is added only with `CONFIG_SYSCTL`.

Dependencies/integration:
- Bound to `CONFIG_ATALK`.
- Shows that proc/sysctl support is modular within the AppleTalk subtree.

Risks:
- None; useful for understanding which observability/config files are optional.

Study notes:
- Core protocol stack exists without proc/sysctl helpers.
