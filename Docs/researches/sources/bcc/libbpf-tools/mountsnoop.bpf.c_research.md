# Research: sources/bcc/libbpf-tools/mountsnoop.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/mountsnoop.bpf.c`
- **Purpose:** eBPF tracepoint collector for mount-related syscalls, pairing syscall entry arguments with exit results and emitting a normalized event.
- **Important symbols/configuration:** Uses `args` hash map keyed by TID to store `struct arg` between entry and exit. `probe_entry()` filters by `target_pid`, timestamps the call, and copies syscall-specific arguments from `union sys_arg`. `probe_exit()` allocates an `event`, computes latency, records mount namespace ID, copies user strings, and submits the record.
- **Dependencies/integration/risks:** Depends on `compat.bpf.h` buffer helpers and ABI from `mountsnoop.h`. Integration is entry/exit correlation for six syscall families. Risks are high event size due to multiple `PATH_MAX` buffers, possible truncation of long user strings, and loss of in-flight state if `reserve_buf()` fails before cleanup.
