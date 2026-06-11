# Research: sources/bcc/src/lua/bcc/bpf.lua

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/lua/bcc/bpf.lua`
- Purpose: high-level Lua wrapper around libbcc for module compilation, function loading, probe attachment, table access, and perf-buffer polling.
- Important symbols: class `BPF`, static registries `open_kprobes/open_uprobes/perf_buffers`, `DEFAULT_CFLAGS`, `cleanup()`, `load_func()`, `attach_kprobe()`, `attach_uprobe()`, `get_table()`, perf-buffer poll helpers.
- Dependencies/config: uses LuaJIT FFI bindings from `bcc.libbcc`, plus `TracerPipe`, `Table`, `Sym`; prepends USDT-generated text when `args.usdt` is provided.
- Integration role: main user-facing Lua API mirroring core BCC workflows.
- Risks: global static registries mean process-wide state and quota enforcement. Probe naming is string-derived and collision-prone. Error handling is mostly `assert`, so failures are abrupt.
