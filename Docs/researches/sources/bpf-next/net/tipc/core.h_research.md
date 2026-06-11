# Research: sources/bpf-next/net/tipc/core.h

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/core.h`
- Purpose: shared internal core header for global TIPC declarations, per-net namespace state, constants, and small utility helpers.
- Important symbols: `struct tipc_net` (node identity, node tables, bearer list, broadcast state, socket hash, name table, topsrv, crypto TX, work accounting), constants like `TIPC_MOD_VER`, `MAX_BEARERS`, `NODE_ID_LEN`, and helpers such as `tipc_net()`, `tipc_netid()`, sequence comparison helpers (`less_eq`, `more`, `less`), and `hash128to32`.
- Configuration/dependencies: pulls in kernel, networking, genetlink, netns, and optional crypto forward declarations; `CONFIG_SYSCTL` controls exported sysctl registration stubs.
- Integration role: this is the central shared state definition for the entire TIPC subsystem; nearly every other TIPC file depends on `struct tipc_net` layout and these helper accessors.
- Risks/study notes: `bearer_list` is sized `MAX_BEARERS + 1`, unlike many loops that iterate `MAX_BEARERS`; sequence helpers implement 16-bit wraparound ordering; `hash128to32` assumes 128-bit input stored as four big-endian words and falls back if XOR collapses to zero.
