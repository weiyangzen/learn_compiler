# Research: sources/bpf-next/tools/lib/bpf/btf_iter.c

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/btf_iter.c`
- Purpose: provides a compact generic iterator over BTF fields, abstracting “which words inside this BTF record are type IDs” versus “which words are string offsets.”
- Important symbols: `btf_field_iter_init()` builds an iteration descriptor based on `enum btf_field_iter_kind` and `btf_kind(t)`; `btf_field_iter_next()` walks top-level fields first, then per-member/per-parameter/per-entry payloads using `struct btf_field_desc`.
- Dependencies/configuration: depends on BTF layout definitions (`struct btf_type`, `struct btf_member`, `struct btf_param`, `struct btf_var_secinfo`, enum kinds) and is written to compile in both kernel and user-space via conditional includes/macros.
- Integration role: this is utility infrastructure for any code that must rewrite BTF references generically without hand-coding per-kind traversals. In this subset, `btf_relocate.c` uses it to rewrite referenced type IDs and string offsets.
- Risks: correctness is entirely table-driven; if a new BTF kind or field layout changes and the descriptor tables are not updated, consumers will silently miss fields or rewrite the wrong ones. Unsupported kinds return `-EINVAL`, so callers must treat init failures as hard errors.
- Study notes: the main idea is that iteration is over raw `__u32` fields inside BTF records, not semantic objects. The `desc` structure encodes both top-level offsets and repeated member offsets, which keeps later rewrite code simple.
