# Research: sources/bpf-next/net/appletalk/sysctl_net_atalk.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/appletalk/sysctl_net_atalk.c`
Purpose: sysctl exposure for AppleTalk AARP timing/retry knobs.

Important symbols/configuration:
- `atalk_table` exports:
  - `aarp-expiry-time`
  - `aarp-tick-time`
  - `aarp-retransmit-limit`
  - `aarp-resolve-time`
- Uses `proc_dointvec_jiffies` for jiffy-based timers and `proc_dointvec` for retry count.

Dependencies/integration:
- Built only with `CONFIG_SYSCTL`.
- Registers under `net/appletalk` in `init_net`.
- Directly manipulates globals defined in `aarp.c`.

Risks:
- No validation beyond generic sysctl handlers; extreme values could distort retry/expiry behavior.

Study notes:
- Small file, but it explains where AARP tuning variables are surfaced administratively.
