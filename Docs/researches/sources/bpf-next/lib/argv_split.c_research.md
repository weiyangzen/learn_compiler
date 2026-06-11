# Research: sources/bpf-next/lib/argv_split.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/argv_split.c`
- Purpose: utility for splitting a whitespace-delimited string into a NULL-terminated `argv` array, with paired `argv_free()`.
- Important symbols: `count_argc()` pre-counts arguments; `argv_split()` duplicates the source string with `kstrndup()`, rewrites whitespace to `'\0'`, and returns pointers into that single backing allocation; `argv_free()` expects the returned pointer shape and frees both the backing string and pointer array.
- Dependencies: uses core string/ctype/slab helpers and exports both symbols for other kernel code.
- Integration role: a small generic parser helper, suitable for sysctl/module-parameter style strings where quoting is explicitly unsupported.
- Risks/study notes: the API contract is slightly non-obvious because the returned pointer is offset by one slot from the original allocation; `argv_free()` compensates with `argv--`. No quote or escape handling is implemented, so callers must not expect shell-like parsing.
