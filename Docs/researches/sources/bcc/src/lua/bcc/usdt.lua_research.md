# Research: sources/bcc/src/lua/bcc/usdt.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/usdt.lua`
Purpose: Lua wrapper for libbcc USDT context creation, probe enabling, argument text generation, and uprobe attachment discovery.

Important symbols/configuration: `Usdt.static.open_contexts` tracks live objects for `cleanup()`. `initialize(args)` accepts either `pid` or `path`, builds a `bcc_usdt_*` context, and asserts success. `enable_probe()` maps probe names to BPF function names. `_get_text()` calls `bcc_usdt_genargs`; `_attach_uprobes()` collects libbcc callback results and calls `bpf:attach_uprobe(args)` per discovered site.

Dependencies/integration: depends on LuaJIT `ffi`, `bcc.libbcc`, and a global `class()` implementation. It bridges high-level Lua tracing setup to libbcc’s C-side USDT discovery.

Risks: lifecycle is manual; `_cleanup()` clears `self.context` but `open_contexts` is never pruned. Callback results are buffered in Lua before attach, which is simple but may allocate more than necessary for large probe sets.

Study notes: callback marshaling preserves `binpath`, `fn_name`, `addr`, and `pid`, so the downstream BPF object must accept those exact keys. `cleanup()` is a process-level sweep rather than object-finalizer-based cleanup.
