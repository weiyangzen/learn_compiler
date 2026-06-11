# Research: sources/bpf-next/tools/lib/bpf/relo_core.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/relo_core.c`
- Purpose: core BPF CO-RE relocation engine; parses relocation access specs, matches local BTF types/specs against target BTF candidates, computes relocation values, and patches BPF instructions.
- Important symbols: `bpf_core_parse_spec()`, `bpf_core_spec_match()`, `bpf_core_calc_relo_insn()`, `bpf_core_patch_insn()`, `__bpf_core_types_are_compat()`, `__bpf_core_types_match()`, `bpf_core_format_spec()`. Helpers split relocation kinds into field/type/enum cases and handle flex arrays, bitfields, and ldimm64 forms.
- Dependencies: heavy use of BTF helpers (`btf_type_by_id`, `btf_array`, `btf_members`, `btf_resolve_size`, `btf_kind_core_compat`), BPF instruction encoding macros, and libbpf/kernel logging shims. Dual build path supports both user space and `__KERNEL__`.
- Integration role: central bridge between emitted CO-RE metadata (`struct bpf_core_relo`) and actual program rewriting. Consumes candidate type lists prepared elsewhere and returns `bpf_core_relo_res` used for final instruction patching.
- Risks/study notes: recursion is depth-limited but still structurally complex; ambiguous candidate matches intentionally fail hard; bitfield handling disables some validation and can poison instructions; load/store size adjustment is only safe for pointers and unsigned integers; anonymous types and unsupported instruction forms are explicitly rejected.
