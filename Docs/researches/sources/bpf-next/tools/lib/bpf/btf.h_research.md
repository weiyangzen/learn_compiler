# Research: sources/bpf-next/tools/lib/bpf/btf.h

Source group: `group-004425-8376f0dfd0a7`
Grouped report: `Docs/researches/groups/group-004425-8376f0dfd0a7_research.md`

## `sources/bpf-next/tools/lib/bpf/btf.h`
Purpose: public libbpf API and inline helper header for BTF/BTF.ext construction, parsing, querying, deduplication, relocation, permutation, dumping, and low-level type inspection.

Important symbols/configuration:
- Section-name constants: `BTF_ELF_SEC`, `BTF_EXT_ELF_SEC`, `BTF_BASE_ELF_SEC`, `MAPS_ELF_SEC`.
- Opaque public handles: `struct btf`, `struct btf_ext`, `struct btf_dump`.
- Object lifecycle/API entry points: `btf__new*()`, `btf__parse*()`, `btf__load_*()`, `btf__free()`, `btf_ext__new/free()`.
- Mutation/build APIs: `btf__add_str()`, `btf__add_type()`, `btf__add_btf()`, plus per-kind builders (`btf__add_int`, `btf__add_struct`, `btf__add_enum64`, `btf__add_func_proto`, `btf__add_datasec`, tags, modifiers, etc.).
- Transformation APIs: `btf__dedup()`, `btf__relocate()`, `btf__distill_base()`, `btf__permute()`.
- Introspection/query APIs: `btf__type_cnt()`, `btf__base_btf()`, `btf__type_by_id()`, `btf__find_by_name*()`, `btf__resolve_size()`, `btf__resolve_type()`, `btf__align_of()`, `btf__raw_data()`, `btf__pointer_size()`, endianness setters/getters.
- Options structs using libbpf’s extensible `sz` pattern: `btf_new_opts`, `btf_dedup_opts`, `btf_permute_opts`, `btf_dump_opts`, `btf_dump_emit_type_decl_opts`, `btf_dump_type_data_opts`.
- Compatibility constants for newer `BTF_KIND_*` values are defined if missing from older kernel headers.
- Inline type helpers wrap raw UAPI layout: `btf_kind()`, `btf_vlen()`, `btf_kflag()`, `btf_is_*()` family, `btf_array()`, `btf_enum()`, `btf_members()`, `btf_member_bit_offset()`, `btf_member_bitfield_size()`, `btf_params()`, `btf_var()`, `btf_var_secinfos()`, `btf_decl_tag()`, and `btf_enum64_value()`.

Dependencies:
- Publicly depends on `<linux/btf.h>`, `<linux/types.h>`, and libbpf common declarations from `libbpf_common.h`.
- ABI assumes consumers understand kernel BTF record layouts enough to use returned `struct btf_type *` and inline accessors safely.

Integration role:
- Declares the stable public surface implemented by `btf.c`.
- Serves both as a high-level API contract and as a low-level decoding toolkit for callers that inspect raw `struct btf_type` records directly.
- The inline compatibility layer helps user code compile against older system UAPI headers while targeting newer BTF kinds.

Risks:
- Many APIs return error-encoded pointers or negative error codes; callers must consistently use `libbpf_get_error()`/errno conventions.
- Split-vs-base semantics are subtle in APIs like `btf__new_split()`, `btf__distill_base()`, and `btf__permute()`.
- Inline accessors assume the pointed-to `struct btf_type` really is the expected kind; misuse can reinterpret arbitrary bytes.
- Header exposes newer BTF kind constants independently of kernel headers, so runtime/tooling support can still lag compile-time availability.

Study notes:
- This header is best read as two layers: API declarations first, then inline binary-layout helpers.
- The options structs and `__last_field` markers show libbpf’s forward/backward-compatible configuration pattern.
- `btf_enum64_value()` is notable: it avoids relying on newer kernel header struct definitions and manually reconstructs the 64-bit value for portability.
