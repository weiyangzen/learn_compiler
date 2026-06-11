# Research: sources/binutils-gdb/readline/readline/tilde.h

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/tilde.h`
- Purpose: public header for the tilde-expansion API/ABI.
- Important symbols/config: `tilde_hook_func_t`, exported hook globals, exported prefix/suffix arrays, and function declarations for `tilde_expand`, `tilde_expand_word`, and `tilde_find_word`.
- Dependencies/integration: wrapped in `extern "C"` for C++; intended for consumers of `libtilde.a` or Readline-integrated callers.
- Risks: ownership is implicit but important: hook returns and expansion results must be malloc/free compatible; `tilde_find_word` is declared here but its implementation is not visible in the provided `tilde.c` body, so treat it as an ABI declaration whose definition is elsewhere or stale.
- Study notes: this file is mostly contract surface; the hooks are the extensibility mechanism worth remembering.
