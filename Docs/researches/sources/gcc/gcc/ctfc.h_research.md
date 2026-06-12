# Research: sources/gcc/gcc/ctfc.h

## Purpose
`ctfc.h` defines GCC's internal representation of a CTF container and declares the APIs used to populate, query, emit, and tear down CTF/BTF debug type information.

## Important APIs/data structures
- Primitive definitions:
  - `ctf_id_t`, `CTF_NULL_TYPEID`, `CTF_INIT_TYPEID`
  - `CTF_STRTAB`, `CTF_AUX_STRTAB`
  - root/non-root flags `CTF_ADD_ROOT`, `CTF_ADD_NONROOT`
- String-table model:
  - `ctf_string_t`
  - `ctf_strtable_t`
- Type payload helpers:
  - `ctf_encoding_t`
  - `ctf_arinfo_t`
  - `ctf_funcinfo_t`
  - `ctf_sliceinfo_t`
  - `ctf_itype_t`
- Type/variable definitions:
  - `ctf_dmdef_t` for struct/union/enum members
  - `ctf_func_arg_t` for function parameters
  - `ctf_decl_tag_t` for declaration/type tags
  - `ctf_dtdef_t` for one type record
  - `ctf_dvdef_t` for one variable record
  - `ctf_srcloc_t` for source locations used mainly by BTF/CO-RE paths
- Hash traits:
  - `ctfc_dtd_hasher`
  - `ctfc_dvd_hasher`
- `ctf_container_t` aggregates:
  - hash tables for types, variables, and ignored vars;
  - both string tables;
  - counters for numbers of types, variables, globals, and vlen bytes;
  - preprocessed output-order arrays for vars/types/global funcs/global objs;
  - debug-oriented byte/string counters.
- Public API groups:
  - lifecycle/output: `ctf_init`, `ctf_output`, `ctf_finalize`, `btf_*`
  - queries: `ctfc_is_empty_container`, `ctfc_get_num_ctf_types`, `ctfc_get_num_ctf_vars`, `ctfc_get_num_vlen_bytes`, `ctf_type_exists`, `ctf_lookup_tree_type`
  - container lookups: `ctf_dtd_lookup`, `ctf_dvd_lookup`, `ctf_dvd_ignore_lookup`
  - string/table helpers: `ctfc_get_strtab`, `init_ctf_strtable`, `ctfc_delete_strtab`, `ctf_add_string`, `ctf_add_cuname`
  - type/variable construction: all `ctf_add_*` entry points
  - BTF traversal/source-location helpers: `traverse_btf_func_types`, `btf_mark_type_used`, `ctfc_get_dtd_srcloc`, `ctfc_get_dvd_srcloc`, `btf_dtd_kind`

## Control flow
- The header establishes the intended producer flow:
  - initialize a translation-unit container;
  - add strings, types, members, functions, tags, and variables as DWARF-derived entities are seen;
  - query counts and vlen sizes for serialization;
  - emit via `ctf_output`;
  - finalize and free the per-TU state.
- `ctf_dtu_d_union_selector` is central to GC traversal: it maps `ctti_info` kind bits to the active member of `ctf_dtdef_t::dtd_u`.
- Inline hasher functions encode the expectation that types and variables are keyed by pointer identity of their associated DWARF DIEs.

## Dependencies
- Pulls in GCC tree infrastructure, fold helpers, and the public CTF/BTF format headers `ctf.h` and `btf.h`.
- Depends on DWARF-facing types from `dwarf2ctf.h`.
- Uses GTY annotations extensively, so the header is tightly coupled to GCC's garbage collector and generated traversal code.

## Integration points
- Shared by the container builder (`ctfc.cc`), the assembler emitter (`ctfout.cc`), and BTF-related code.
- The public constructors are designed as the translation boundary between DWARF-like semantic types and final CTF/BTF section records.
- The output-order arrays inside `ctf_container_t` are consumed during serialization and should be treated as emitter-facing caches rather than primary storage.

## Risks
- This header mirrors CTF layout closely, so any mismatch with `ctf.h`/`btf.h` semantics can break section consumers.
- The union-heavy `ctf_dtdef_t` structure depends on correct `ctti_info` kind bits; errors here affect GC, serialization, and later readers simultaneously.
- Several fields are documented as debugging-only, which suggests potential churn or cleanup risk for downstream code that starts depending on them.
- Because structs are public, callers can accidentally mutate invariants instead of using the `ctf_add_*` APIs.

## Test/build signals
- GTY annotations and generated GC support are a major build signal; breakage here usually appears at generation or link time.
- Inline hasher functions and declared APIs must remain consistent with `ctfc.cc` and `ctfout.cc` or compilation will fail.
- Functional validation is indirect: serialized CTF/BTF consumers and GCC checking assertions catch most schema misuse.
