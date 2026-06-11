# Research: sources/bpf-next/net/sunrpc/debugfs.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/debugfs.c`
- Purpose: debugfs exposure for SUNRPC clients, transports, task lists, and optional fault injection controls.
- Important symbols: per-client `tasks` seqfile, per-transport `info` seqfile, registration helpers `rpc_clnt_debugfs_register` / `rpc_xprt_debugfs_register`, and `fail_sunrpc` debug knobs when enabled.
- Dependencies: debugfs, seq_file, RPC client/transport internals, and `fail.h`.
- Integration role: creates `/sys/kernel/debug/sunrpc/...` views that let developers inspect live task queues, transport identity/state, and fault-injection toggles.
- Risks: debug paths directly inspect live client/transport internals, so they depend on refcount/locking discipline being correct; output is diagnostic, not stable ABI.
- Study notes: useful companion to `clnt.c` and cache code when studying runtime behavior, especially task state and selected fault injection.
