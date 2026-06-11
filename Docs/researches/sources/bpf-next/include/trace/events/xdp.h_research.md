# Research: sources/bpf-next/include/trace/events/xdp.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/xdp.h`
- Purpose: traces XDP exceptions, TX, redirects, cpumap/devmap activity, memory allocator connect/disconnect, and XDP link attach failures.
- Important symbols/config: macro-generated enum exports for XDP actions and XDP memory types; `xdp_redirect_template` handles both devmap-style redirects and plain ifindex redirects via the `BPF_MAP_TYPE_UNSPEC && map_id == INT_MAX` convention; `CONFIG_BPF_SYSCALL` gates cpumap/devmap events.
- Dependencies/integration: depends on netdevice, BPF prog/map metadata, XDP RXQ and allocator structs, and `xdp_priv.h`; these events bridge networking and BPF observability.
- Risks/study notes: redirect target interpretation is conditional and subtle; plain redirect wrappers (`_trace_xdp_redirect*`) are part of the contract other code will use.
