# Research: sources/babeltrace/src/ctf-writer/resolve.c

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/resolve.c`
- Purpose: resolves dynamic field references for sequence lengths and variant tags across CTF scopes by turning path strings into `bt_ctf_field_path` objects and target field-type pointers.
- Important symbols: `resolve_context` with six root scopes, `type_stack`/`type_stack_frame`, `absolute_path_prefixes`, `pathstr_to_ptokens()`, `ptokens_to_field_path()`, `relative_ptokens_to_field_path()`, `validate_target_field_path()`, `resolve_sequence_or_variant_type()`, and `bt_ctf_resolve_types()`.
- Dependencies and role: depends on `field-types.h`, `field-path.h`, `values.h`, object refs, GLib lists/arrays, and visible scope enums from the public writer headers. This is the bridge between textual dynamic references and runtime-resolved schema links.
- Risks/study notes: environment references (`env.`) are explicitly unsupported here. Relative resolution forbids forward references within the same structural level and rejects ancestor/self targeting. Arrays/sequences use child index `-1` as a sentinel path entry, which is important when reading generated `field_path` objects.
