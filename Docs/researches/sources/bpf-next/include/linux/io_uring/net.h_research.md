# Research: sources/bpf-next/include/linux/io_uring/net.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io_uring/net.h`
- Purpose: narrow declaration point for socket-related `uring_cmd` handling.
- Important symbols/config: single API `io_uring_cmd_sock(struct io_uring_cmd *cmd, unsigned int issue_flags)` with a !`CONFIG_IO_URING` stub returning `-EOPNOTSUPP`.
- Dependencies/integration/risks/study notes: intentionally minimal; it decouples networking users from deeper io_uring internals. Study value is mostly in seeing how subsystems offer opt-in integration with compile-time stubs.
