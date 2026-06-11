# Research: sources/bpf-next/kernel/trace/trace_btf.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_btf.c`
- Purpose: small BTF utility layer for trace code: find function prototypes and struct members, including members nested in anonymous structs/unions.
- Important symbols/configuration: `btf_find_func_proto()` resolves a function name to a `BTF_KIND_FUNC_PROTO` and returns the owning `struct btf` via `btf_p`; `btf_get_func_param()` returns the inline `struct btf_param` array and parameter count; `btf_find_struct_member()` searches direct and anonymous-nested struct members, tracking extra offset through `anon_offset`.
- Dependencies: generic BTF APIs (`bpf_find_btf_id`, `btf_type_by_id`, `btf_type_skip_modifiers`, `btf_name_by_offset`, `btf_put`) and slab helpers.
- Integration role: provides trace-side introspection helpers for code that needs BTF-backed parameter/member discovery without duplicating traversal logic.
- Risks and study notes: caller ownership is important: successful `btf_find_func_proto()` requires a later `btf_put(*btf_p)`. Anonymous nesting search uses a fixed `BTF_ANON_STACK_MAX` of 16, so deeper nesting silently stops being traversed. `btf_find_struct_member()` only accepts struct roots, not unions, even though it follows anonymous struct/union members beneath them.
