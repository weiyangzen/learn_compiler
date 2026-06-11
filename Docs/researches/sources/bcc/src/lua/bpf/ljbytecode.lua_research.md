# Research: sources/bcc/src/lua/bpf/ljbytecode.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/ljbytecode.lua`
Purpose: LuaJIT bytecode decoder adapter used by the compiler.

Important symbols/configuration: `decode_ins(func, pc)` reads `jit.util.funcbc`, interprets mode bits, resolves jump targets/constants/upvalues, and converts opcode numbers to mnemonic strings via `jit.vmdef.bcnames`. Exports `decoder(func)`, `dump(func)`, and `funcinfo(...)`.

Dependencies/integration: depends on `jit.util`, `jit.vmdef`, and `bit`. It is the front-end from LuaJIT bytecode into `bpf.lua`’s opcode dispatch.

Risks: explicitly targets LuaJIT 2.0 bytecode conventions; version drift could break mode decoding. It assumes valid function objects and lets underlying APIs throw on bad input.

Study notes: this module does not optimize; it only exposes portable bytecode structure. The compiler’s opcode table keys (`ADDVN`, `TGETS`, etc.) come directly from here.
