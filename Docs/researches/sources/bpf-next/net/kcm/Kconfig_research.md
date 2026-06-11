# Research: sources/bpf-next/net/kcm/Kconfig

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/kcm/Kconfig`
Kconfig for AF_KCM.

Important symbols and configuration:
- `CONFIG_AF_KCM` is tristate, depends on `INET`, and selects `BPF_SYSCALL` and `STREAM_PARSER`.
- Help text describes KCM as multiplexing message-based protocols over kernel connections like TCP.

Dependencies and integration role:
- Explains why the implementation later assumes TCP lower sockets, BPF socket filters, and strparser support.

Risks and study notes:
- The `select` lines are significant: BPF parser programs and stream parser infrastructure are mandatory for the implementation.
