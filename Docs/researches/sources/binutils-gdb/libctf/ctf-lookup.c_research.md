# Research: sources/binutils-gdb/libctf/ctf-lookup.c

Source group: `group-000514-6adc5d1e3845`
Grouped report: `Docs/researches/groups/group-000514-6adc5d1e3845_research.md`

## `sources/binutils-gdb/libctf/ctf-lookup.c`
- Purpose: implements name/type/symbol/variable/enumerator lookup and iteration over symbol-bearing entries.
- Important symbols:
  - Parent-pointer cache maintenance: `grow_pptrtab`, `refresh_pptrtab`.
  - C type-name parser: `ctf_lookup_by_name_internal` with qualifier skipping via `isqualifier`.
  - ID lookup: `ctf_lookup_by_id`.
  - Variable lookup: `ctf_lookup_variable_here`, `ctf_lookup_variable`.
  - Enumerator lookup: `ctf_lookup_enumerator`, `ctf_lookup_enumerator_next`.
  - Symbol resolution machinery: `ctf_lookup_symbol_name`, `ctf_lookup_symbol_idx`, `ctf_try_lookup_indexed`, `ctf_lookup_by_sym_or_name`.
  - Symbol iteration: `ctf_symbol_next`, `ctf_symbol_next_static`.
- Dependencies:
  - Uses `ctf_lookups[]`, `ctf_ptrtab`, `ctf_pptrtab`, static symbol sections, dynamic symbol hashes, and iterator state from `ctf_dict_t`.
  - Relies on ELF symbol conversion helpers and string lookup APIs.
- Integration role:
  - This is the main query surface over the structures built during open/init (`ctf-open.c`) and updated during linking (`ctf-link.c`).
  - It bridges both static on-disk data and dynamic additions stored in hashes/lists.
- Risks / edge cases:
  - `ctf_lookup_by_name_internal` is intentionally not a full C parser; complex declarators may fail with `ECTF_SYNTAX`.
  - Pointer lookup uses caches with special handling because zero is a valid type ID sentinel meaning “unknown/not found”.
  - Symbol lookup behavior changes depending on whether symtabs are indexed, 1:1 translated, or linker-shuffled dynamic hashes exist.
  - `ctf_symbol_next` mixes dynamic entries before static ones; mutations during iteration can perturb results.
- Study notes:
  - The perfect-hash-style `isqualifier()` is a local micro-optimization.
  - The lookup stack prefers child/dynamic overrides, then falls back to parent/static data.
