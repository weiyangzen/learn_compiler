# Research: sources/bpf-next/net/9p/mod.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/mod.c`
- Purpose: 9P module entry point plus transport-module registry and debug plumbing.
- Important symbols: debug global `_p9_debug()` under `CONFIG_NET_9P_DEBUG`, transport list/lock, `v9fs_register_trans()`, `v9fs_unregister_trans()`, `v9fs_get_trans_by_name()`, `v9fs_get_default_trans()`, `v9fs_put_trans()`, `init_p9()`, `exit_p9()`.
- Dependencies: module loader, transport ABI, client/error init.
- Integration role: lets transport backends self-register, supports on-demand module loading by name, initializes client request cache and error mappings at module load.
- Risks: default transport selection falls back through a fixed priority list and then any registered transport; behavior depends on module availability at runtime.
- Study notes: transport lookup grabs module refs with `try_module_get()`, so callers must always `v9fs_put_trans()`.
