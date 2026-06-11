# Research: sources/bcc/src/lua/bpf/spec/decoder_spec.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/spec/decoder_spec.lua`
Purpose: tests the LuaJIT bytecode decoder wrapper.

Important symbols/configuration: uses a simple function `f = function (x) return x + 1 end`, verifies the first decoded opcode is `ADDVN`, spies on `jit.util.funcbc`, asserts errors on bad input, and calls `bytecode.dump(f)`.

Dependencies/integration: depends on `bpf.ljbytecode` and `jit.util`; assumes a spy-capable test framework.

Risks: opcode expectation is LuaJIT-version-sensitive. Bad-input cases rely on underlying decoder errors rather than custom validation.

Study notes: this is a narrow unit test for the frontend decoder, not the compiler itself.
