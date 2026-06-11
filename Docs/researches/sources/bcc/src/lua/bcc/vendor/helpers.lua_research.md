# Research: sources/bcc/src/lua/bcc/vendor/helpers.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/vendor/helpers.lua`
Purpose: global helper/bootstrap module that patches standard libraries, adds utility functions, installs strict global access, and exposes logging/class helpers.

Important symbols/configuration: overrides `string.format` to support `%p` for `uint64_t` FFI pointers; adds `string.starts`, `lstrip`, `ends`, `escape`, `split`; table helpers (`count`, `bsearch`, `join`, `build`, `values`, `tuples`); `os.exists`, `os.spawn`; colored `log.info`; strict `_G` metatable; `rawset(_G, "class", require("bcc.vendor.middleclass"))`.

Dependencies/integration: depends on LuaJIT `ffi`, debug APIs, and bundled `middleclass`. This file is foundational: later code assumes `class`, string extensions, and strict globals exist.

Risks: monkey-patching `string.format`, `_G`, and string metatable changes runtime semantics globally. `table.tuples` appears buggy: it references `t` instead of parameter `T`, so iteration would fail. `os.spawn` shells arbitrary formatted strings, which is simple but injection-prone.

Study notes: colon-call usage like `line:starts("CPU:")` relies on these string helpers. Strict-global enforcement is useful for catching typos but makes module load order important.
