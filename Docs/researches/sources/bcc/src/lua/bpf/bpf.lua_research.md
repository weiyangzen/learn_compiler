# Research: sources/bcc/src/lua/bpf/bpf.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/bpf.lua`
Purpose: core LuaJIT-to-eBPF compiler/runtime bridge, plus map, socket, tracepoint, kprobe, uprobe, and tracelog helpers.

Important symbols/configuration: `create_emitter()` builds the single-pass code generator state (`V`, `code`, `Vstate`) and implements register allocation, spilling, constant folding, loads/stores, comparisons, helper calls, map operations, and bytecode opcode handlers in `BC`. `compile(prog, params)` decodes LuaJIT bytecode and feeds opcodes into the emitter. Runtime helpers include `map()`, `socket()`, `tracepoint()`, `kprobe()`, `uprobe()`, `tracelog()`, and disassembly helpers `dump()`/`dump_string()`.

Dependencies/integration: depends heavily on `ffi`, `bit`, `syscall`, `bpf.ljbytecode`, `bpf.cdef`, `bpf.proto`, and `bpf.builtins`; loads `bpf.elf` dynamically for uprobes. This is the integration hub for compilation and kernel attachment.

Risks: many explicit `NYI` branches show partial opcode/type coverage. The compiler is stateful and verifier-sensitive; bugs in null-guard tracking, shadow copies, or spill/fill compensation can yield invalid eBPF. Several code paths rely on kernel/libsyscall behavior and exact structure layouts.

Study notes: start with `compile()`, then `create_emitter()`, then `BC` opcode handlers. The emitted code model tracks both compile-time constants and runtime storage, which is the main design idea. Specs in `spec/codegen_spec.lua` document expected output patterns better than prose.
