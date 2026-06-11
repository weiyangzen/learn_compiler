# Research: sources/binutils-gdb/readline/readline/rltypedefs.h

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/rltypedefs.h`
- Purpose: function-pointer typedef catalog for public and legacy Readline APIs.
- Important symbols: deprecated old-style `Function`, `VFunction`, `CPFunction`, `CPPFunction`; current callback types such as `rl_command_func_t`, `rl_compentry_func_t`, `rl_completion_func_t`, `rl_hook_func_t`, `rl_getc_func_t`, `rl_voidfunc_t`.
- Dependencies: standard `FILE *`-using typedefs assume stdio has been included by consumers before some uses, consistent with `readline.h`.
- Integration role: stabilizes callback signatures across headers and translation units; essential for public ABI and keymap/completion hook interfaces.
- Risks: deprecated aliases remain for compatibility and may prolong old API usage; ABI depends on these exact signatures.
- Study notes: useful reference when reading public globals storing hook pointers.
