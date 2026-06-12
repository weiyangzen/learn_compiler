# Research: sources/gcc/gcc/ctfc.cc

## Purpose
`ctfc.cc` builds GCC's in-memory CTF container for a translation unit. It owns type, variable, and string-table insertion; enforces uniqueness keyed by DWARF DIEs; and exposes the construction APIs later consumed by `ctfout.cc` and BTF generation.

## Important APIs/data structures
- Global container handle: `tu_ctfc`, returned by `ctf_get_tu_ctfc`.
- Hash-backed container members:
  - `ctfc_types` for `ctf_dtdef_t`
  - `ctfc_vars` for `ctf_dvdef_t`
  - `ctfc_ignore_vars` for non-defining declarations to skip later
- Core insertion/lookup helpers:
  - `ctf_dtd_insert` / `ctf_dtd_lookup`
  - `ctf_dvd_insert` / `ctf_dvd_lookup`
  - `ctf_dvd_ignore_insert` / `ctf_dvd_ignore_lookup`
- String-table helpers:
  - `ctfc_get_strtab`, `ctfc_get_strtab_len`
  - `ctfc_strtable_append_str`, `ctfc_strtable_add_str`
  - `ctf_add_string`, `ctf_add_cuname`
- Type-construction helpers:
  - generic builders `ctf_add_generic`, `ctf_add_encoded`
  - public constructors `ctf_add_reftype`, `ctf_add_type_tag`, `ctf_add_decl_tag`, `ctf_add_forward`, `ctf_add_typedef`, `ctf_add_slice`, `ctf_add_float`, `ctf_add_integer`, `ctf_add_unknown`, `ctf_add_pointer`, `ctf_add_array`, `ctf_add_enum`, `ctf_add_function`, `ctf_add_sou`
  - list appenders `ctf_dmd_list_append`, `ctf_farg_list_append`
  - member/arg population APIs `ctf_add_enumerator`, `ctf_add_member_offset`, `ctf_add_function_arg`
- Variable/type existence helpers:
  - `ctf_add_variable`
  - `ctf_lookup_tree_type`
  - `ctf_type_exists`
- Lifecycle helpers:
  - `ctf_init`
  - internal container/string-table init and deletion routines
  - `ctfc_delete_container`
- Miscellaneous:
  - `ctfc_is_empty_container`, `ctfc_get_num_ctf_types`, `ctfc_get_num_ctf_vars`, `ctfc_get_num_vlen_bytes`
  - `ctf_dtu_d_union_selector` for GTY union discrimination.

## Control flow
- `ctf_init` delegates to container initialization, creating one CTF container per translation unit.
- Type and variable creation follow a common pattern:
  - allocate/zero a definition object;
  - assign the next type or variable identifier and fill the CTF metadata fields;
  - attach names through the main or auxiliary string table;
  - append member/argument lists where applicable;
  - insert into the appropriate hash table, asserting duplicates do not occur.
- `ctf_type_exists` and the `*_lookup` helpers use DWARF DIE identity as the deduplication key, keeping container records aligned with earlier DWARF-driven discovery.
- `ctf_add_variable` can also register non-defining declarations for later suppression by inserting dummy entries into `ctfc_ignore_vars`.
- String handling is append-only and intentionally does not deduplicate strings in the compiler; offsets are tracked incrementally as strings are appended.
- `ctfc_delete_container` tears down string tables and the preprocessed arrays used by emission, enabling reuse of the compiler process.

## Dependencies
- Depends on `ctfc.h` for all CTF/BTF data structures and hash traits.
- Uses DWARF-facing concepts from `dwarf2ctf.h` and `dw_die_ref`.
- Uses GCC garbage-collected allocation (`ggc_*`) and diagnostic support (`diagnostic-core.h`).
- Binds to target-independent compiler state through `target.h`, `toplev.h`, and core GCC headers.

## Integration points
- `dwarf2ctf.cc` is the intended producer-side client; it calls `ctf_add_*` while translating DWARF-ish type information into CTF/BTF container records.
- `ctfout.cc` consumes the completed container for serialization.
- BTF support shares the same container model, including type/source-location queries and the global-function traversal hook declared in the header.
- The separate ignore table for variables exists specifically to reconcile declaration/definition patterns before emission.

## Risks
- Uniqueness relies on stable DWARF DIE identity; if upstream generation changes keying behavior, type deduplication can silently fail or over-merge.
- The implementation deliberately avoids string deduplication, which simplifies offsets but can grow section size.
- Type construction is highly format-specific: incorrect `ctti_info`, vlen, size, or union-member population will not self-heal later in `ctfout`.
- Preprocessed arrays stored on the container are non-owning references; lifecycle mistakes can leave stale pointers after container deletion or re-init.

## Test/build signals
- The file contains many `gcc_assert` checks for duplicate insertions, expected counts, and structural assumptions, which serve as checking-build signals.
- Successful generation requires GTY compatibility for all container-owned structures and inclusion of generated GC support.
- There are no local unit tests; validation comes from later CTF/BTF emission succeeding and from consumers accepting the serialized sections.
