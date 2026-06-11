# Research: sources/bpf-next/drivers/accessibility/speakup/utils.h

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/utils.h`
- Purpose: userspace helper header for Speakup utilities, providing a simple keyword hash table, file-open/error helpers, and parsing support.
- Important symbols: `struct st_key`, global tables/state (`key_table`, `extra_keys`, `infile`, `filename`, `lc`), and inline helpers `open_input()`, `oops()`, `hash_name()`, `find_key()`, `add_key()`.
- Dependencies/integration: uses `FILE *`, `fopen()`, `fprintf()`, `strdup()`, and character classification; this is not kernel code despite living under the driver tree.
- Risks/study notes: this header defines storage, not just declarations, so it is meant for single-TU inclusion. It also relies on libc symbols beyond `<stdio.h>` being available from includers. `hash_name()` lowercases in place, so callers give up original casing.
