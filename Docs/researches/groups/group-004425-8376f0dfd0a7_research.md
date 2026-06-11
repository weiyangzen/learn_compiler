## `sources/bpf-next/tools/lib/bpf/btf.c`
Purpose: core libbpf implementation for BTF and `.BTF.ext` handling. It owns parsing raw/ELF/kernel-sourced BTF, validating headers/types/strings, representing split-vs-contiguous BTF in memory, serializing back to raw form, loading into the kernel, mutating/building new BTF programmatically, deduplicating/distilling/relocating/permuting types, and parsing `.BTF.ext` metadata.

Important symbols/configuration:
- `struct btf`: central mutable state for raw/native/swapped blobs, type section, string section/dedup set, optional layout section, split-BTF base linkage, FD, pointer size, endianness, and mutability flags.
- `layouts[]`: built-in kind layout table for known `BTF_KIND_*`; unknown kinds can be parsed via optional layout metadata.
- Parsing/validation pipeline: `btf_parse_hdr()`, `btf_parse_str_sec()`, `btf_parse_layout_sec()`, `btf_parse_type_sec()`, `btf_sanity_check()`.
- Type/query helpers: `btf__type_by_id()`, `btf__find_by_name*()`, `btf__resolve_size()`, `btf__align_of()`, `btf__resolve_type()`, pointer-size/endian getters/setters.
- Mutation/building: `btf_ensure_modifiable()`, `btf__add_str()`, `btf__add_type()`, `btf__add_btf()`, and the large family of `btf__add_*()` constructors for all major BTF kinds.
- Kernel/ELF integration: `btf_parse_elf()`, `btf__parse*()`, `btf_load_into_kernel()`, `btf__load_vmlinux_btf()`, `btf__load_module_btf()`, `btf_load_from_kernel()`.
- `.BTF.ext`: `struct btf_ext` lifecycle, `btf_ext_parse*()`, endian swapping, raw-data export, visitation helpers for type IDs and string offsets.
- Dedup engine: `struct btf_dedup`, multi-pass `btf__dedup()` with string dedup, primitive dedup, struct/typedef graph equivalence, FWD resolution, reference-type dedup, compaction, and remapping.
- Distillation/permutation: `btf__distill_base()` creates minimal base+split pairs; `btf__permute()` reorders type IDs and fixes references.

Dependencies:
- Kernel/UAPI BTF definitions from `<linux/btf.h>` and BPF syscalls/helpers from `bpf.h`/`libbpf.h`.
- ELF parsing via `libelf`/`gelf`.
- Internal utilities from `libbpf_internal.h`, `hashmap.h`, and `strset.h`.
- Hidden helpers/macros not shown here are critical: `btf_field_iter_*`, `bpf_btf_load`, `btf_relocate`, `libbpf_err*`, `pr_warn/pr_debug`, `str_is_empty`, etc.

Integration role:
- This is the implementation behind the public API declared in `btf.h`.
- It bridges userspace BTF producers/consumers with ELF files, kernel BTF repositories (`/sys/kernel/btf/*`), and BPF verifier-facing load paths.
- It also acts as the normalization layer for advanced workflows: split BTF relocation, CO-RE-related `.BTF.ext` metadata upkeep, deduplication, and base-BTF distillation for relocatable artifacts.

Risks:
- Heavy reliance on exact binary layout and section offsets; malformed inputs can trigger many rejection paths.
- Uses recursive/graph equivalence logic with depth caps (`MAX_RESOLVE_DEPTH`, explicit depth-limited identical-type checks); pathological graphs can still be subtle.
- Mutation code is partly transactional (`btf__add_btf()` rolls back visible state) but some operations may leave extra allocated/deduped strings on failure.
- GNU-style `void *` arithmetic is used pervasively; portability assumes compiler support consistent with kernel/libbpf builds.
- Endianness handling is careful but complex: native/swapped cached blobs, header/type/layout/info swapping, and `.BTF.ext` swap order are all correctness-sensitive.
- Split/base interactions are subtle: `start_id`, `start_str_off`, ownership, distilled bases, and relocation must remain coherent.

Study notes:
- Read in phases: object model (`struct btf`), parse/validate path, mutation APIs, then dedup algorithm.
- The dedup code is the densest area; focus on `map`, `hypot_map`, graph equivalence, and compaction/remap flow.
- `.BTF.ext` support is narrower than main BTF: it mostly validates, byte-swaps, exports raw data, and rewrites referenced type/string IDs.
- `btf_ensure_modifiable()` is a key state transition: contiguous raw input becomes independently owned type/string/layout storage plus `strset`.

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
