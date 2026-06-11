# Research: sources/bcc/tests/lua/test_clang.lua

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/lua/test_clang.lua`
- Purpose: broad Lua binding smoke suite for compiling BPF text, loading functions, map formatting/parsing, exported maps, and error propagation.
- Important symbols/config: `BPF:new{text=..., debug=..., cflags=...}`, `load_func`, `load_funcs`, table `key_sprintf/leaf_sprintf/leaf_scanf`, `BPF_TABLE_PUBLIC`, syntax-error assertion.
- Dependencies: `test_helper`, Lua `ffi` in some cases, BCC Lua bindings.
- Integration role: validates that the Lua frontend can express common BPF patterns and invoke the same compiler/runtime surfaces as the C++/Python APIs.
- Risks/study notes: mostly compile/load tests, so runtime behavior is lightly covered; many cases depend on kernel headers being available to Clang.
