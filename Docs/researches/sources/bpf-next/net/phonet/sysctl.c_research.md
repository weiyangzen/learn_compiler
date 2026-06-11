# Research: sources/bpf-next/net/phonet/sysctl.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/sysctl.c`
Purpose: exposes `/proc/sys/net/phonet/local_port_range` and stores the dynamic local port allocation range.

Important symbols/configuration:
- Default range is `0x40..0x7f`.
- `phonet_get_local_port_range()` reads the range under `seqlock`.
- `proc_local_port_range()` validates min/max ordering and uses `proc_dointvec_minmax`.
- `phonet_sysctl_init()` registers the `net/phonet` sysctl table.

Dependencies:
- Consumed by `pn_sock_get_port()` in `socket.c`.

Integration role:
- Sole visible tunable affecting automatic local port allocation.

Risks:
- Only `init_net` registration is visible here; no per-netns sysctl table handling in this file.

Study notes:
- Small but ABI-relevant because it directly changes bind/autobind behavior.
