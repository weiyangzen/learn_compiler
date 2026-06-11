# Research: sources/bcc/src/lua/bcc/vendor/argparse.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/vendor/argparse.lua`
Purpose: bundled pure-Lua argument parser with a DSL for parsers, commands, options, flags, mutex groups, usage/help generation, and error-tolerant parsing.

Important symbols/configuration: custom `class()` builds `Parser`, `Command`, `Argument`, `Option`, `ElementState`, and `ParseState`. Properties such as `args`, `count`, `default`, `action`, `convert`, `target`, and `defmode` drive runtime behavior. Built-in actions include `store_true`, `store_false`, `store`, `count`, `append`, and `concat`. `Parser:parse()` exits on error; `Parser:pparse()` returns `(ok, result_or_err)`.

Dependencies/integration: standalone vendored module; only uses Lua stdlib/debug. It is a general CLI/config layer likely used by Lua tools in this subtree.

Risks: large stateful parser with many corner cases around defaults, repeated invocations, and varargs. Help/action callbacks call `os.exit`, so embedding contexts must opt into `pparse()` if they need recoverable errors. Suggestion logic (`get_tip`) is edit-distance-lite and string-only.

Study notes: the file mixes declarative parser construction with imperative parse state machines; `ElementState` is the core abstraction to study first. Mutex handling is explicit and enforced at option invocation time, not after full parse.
