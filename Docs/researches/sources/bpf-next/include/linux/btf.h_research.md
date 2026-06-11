# Research: sources/bpf-next/include/linux/btf.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/btf.h`
Purpose: central in-kernel BTF API for type inspection, formatting, verifier-facing kfunc metadata, and BPF/BTF integration. Important content includes kfunc flag macros (`KF_*`), BTF/kfunc helper structs, many type predicates/accessors (`btf_type_is_*`, `btf_members`, `btf_array`, etc.), ID-set lookup helpers using `bsearch()`, and CONFIG-gated APIs for relocation, struct_ops, iterators, kfunc registration, and program-context validation. Dependencies are heavy: `linux/types.h`, `linux/bpfptr.h`, `linux/bsearch.h`, `linux/btf_ids.h`, and UAPI BTF/BPF headers; integration role is a core ABI/metadata layer shared by the BPF verifier, loaders, and pretty-printers. Risks/study notes: this header encodes many layout assumptions through pointer casting `(t + 1)`, exposes duplicate-style helpers (`btf_type_is_int`/`btf_is_int`, `btf_type_is_ptr`/`btf_is_ptr`), and its CONFIG fallback stubs change behavior significantly across build configs.
