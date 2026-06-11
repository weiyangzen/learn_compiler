# Research: sources/bcc/src/lua/bpf/spec/codegen_spec.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/spec/codegen_spec.lua`
Purpose: primary compiler regression suite asserting emitted eBPF assembly strings for many language/compiler features.

Important symbols/configuration: `normalize_code()` canonicalizes whitespace for comparisons. `compile(t)` compiles via `require('bpf')` and compares `bpf.dump_string(code, 1, true)` against `t.expect`. `makemap()` builds mock map descriptors with fd `42`.

Dependencies/integration: depends on `ffi`, `syscall`, and the `bpf` package; intended for a Busted-style test runner. It exercises constants, variable handling, packet access, stack memory, maps, and control flow.

Risks: expected output strings encode current codegen shape very tightly, so harmless instruction reshuffling will break tests. Comments note several known non-optimized cases (`NYI`, dead stores, zero-fill).

Study notes: this file is the best executable specification for compiler behavior. The test corpus also documents intended semantics for NULL checks, map access lowering, and dissector addressing.
