# Research: sources/binutils-gdb/sim/rx/syscalls.h

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/rx/syscalls.h`
Purpose: public interface for RX syscall callback plumbing and syscall dispatch.

Important symbols/configuration:
- Declares opaque `struct host_callback_struct`.
- Exports `set_callbacks`, `get_callbacks`, `rx_syscall`.

Dependencies:
- Consumed by `rx.c` and any simulator front-end configuring host callbacks.

Integration role:
- Small boundary header between RX execution core and syscall subsystem.

Risks:
- No include guard in the snippet.
- Interface exposes global singleton-style callback state rather than per-instance state.

Study notes:
- Minimal header; most behavior lives entirely in `syscalls.c`.
