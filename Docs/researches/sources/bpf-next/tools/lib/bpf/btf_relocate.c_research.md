# Research: sources/bpf-next/tools/lib/bpf/btf_relocate.c

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/btf_relocate.c`
- Purpose: relocates split BTF built against a distilled base BTF so that it instead points at a real base BTF, rewriting both type IDs and string offsets.
- Important symbols: `struct btf_relocate` holds relocation state and maps; `btf_relocate()` is the entry point; `btf_relocate_validate_distilled_base()`, `btf_relocate_map_distilled_base()`, `btf_relocate_rewrite_type_id()`, and `btf_relocate_rewrite_strs()` implement the pipeline. `BTF_IS_EMBEDDED` is a sentinel used while validating embedded struct/union compatibility.
- Dependencies/configuration: uses BTF core APIs plus `btf_field_iter_*` to generically traverse ID and string fields. User/kernel dual-build support is handled with macro remapping of libbpf-style names to kernel helpers. Sorting/searching uses `qsort` and a custom leftmost-match binary search over `struct btf_name_info`.
- Integration role: this is the compatibility layer between a compact “distilled” base type universe and the actual target kernel/module base BTF. It enables split BTF produced against one base view to be rebound to another as long as named type compatibility holds.
- Risks: matching is mostly name-based with selective size checks, so ambiguity is a central failure mode. The code explicitly errors when multiple base candidates share the same name and size. Embedded composite matching is stricter because size mismatches would invalidate layout assumptions. Any unmapped distilled type or string aborts relocation.
- Study notes: understand the three spaces involved: distilled base IDs, real base IDs, and split IDs. The algorithm first pre-fills split-ID remapping, then maps distilled base types to real base types, then rewrites split references. The embedded-composite pre-pass is key to why some struct/union mappings require exact size matches.
