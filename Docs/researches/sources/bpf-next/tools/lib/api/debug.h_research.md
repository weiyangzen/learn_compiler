# Research: sources/bpf-next/tools/lib/api/debug.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/debug.h`
- Purpose: public logging callback typedef and setter declaration.
- Important symbols: `typedef int (*libapi_print_fn_t)(const char *, ...);`, `libapi_set_print(...)`.
- Dependencies: none.
- Integration role: exported customization point for libapi logging.
- Risks: varargs callback signature means wrappers must be true `printf`-style functions.
- Study notes: does not expose the internal `pr_*` macros, only configuration.
