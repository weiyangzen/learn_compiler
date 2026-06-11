# Research: sources/binutils-gdb/readline/readline/savestring.c

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/savestring.c`
- Purpose: function-form `savestring` retained for backward compatibility after removing the macro from public headers.
- Important symbols: `char *savestring(const char *s)`.
- Dependencies: `config.h`, `<string.h>`, `xmalloc.h`.
- Integration role: provides a linkable symbol for old code while internal code may still use the `savestring` macro from `rldefs.h`.
- Risks: duplicates the macro concept in `rldefs.h`; callers must link against this object if they expect a real symbol.
- Study notes: tiny compatibility shim, but relevant for ABI/backward compatibility.
