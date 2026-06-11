# Research: sources/binutils-gdb/libctf/ctf-impl.h

Source group: `group-000514-6adc5d1e3845`
Grouped report: `Docs/researches/groups/group-000514-6adc5d1e3845_research.md`

## `sources/binutils-gdb/libctf/ctf-impl.h`
- Purpose: central internal header for libctf implementation. It defines the private object model, compiler-attribute macros, core structs, iterator state, flags, and nearly all internal function prototypes.
- Important symbols/configuration:
  - Attribute/config macros: `_libctf_printflike_`, `_libctf_unlikely_`, `_libctf_unused_`, `_libctf_malloc_`, `_libctf_nonnull_`.
  - Runtime assertion policy: `ctf_assert` uses `assert()` only in hash-debug builds; otherwise routes through `ctf_assert_internal`.
  - Key opaque/private types: `ctf_dynhash_t`, `ctf_dynset_t`, `ctf_hash_t`, `ctf_next_t`.
  - Core object: `struct ctf_dict`, which holds loaded CTF buffers, string tables, symbol tables, type/name hashes, dynamic definitions, linker state, dedup state, and error state.
  - Link/dedup helper structs: `ctf_link_type_key_t`, `ctf_type_id_key_t`, `ctf_dedup_t`, `ctf_archive_internal`.
  - Flag macros: `LCTF_CHILD`, `LCTF_LINKING`, `LCTF_STRICT_NO_DUP_ENUMERATORS`; type/index helpers like `LCTF_TYPE_ISPARENT`, `LCTF_INDEX_TO_TYPEPTR`.
- Dependencies: `config.h`, public CTF headers, SHA1 helper, BFD/ELF headers, `hashtab.h`, i18n header, stdlib/stdint/sys types.
- Integration role:
  - All source files in this subset include this header; it is the internal ABI contract for libctf itself.
  - It ties together the hash layer, open/load path, lookup machinery, dedup/link logic, string atom handling, and iterator protocol.
- Risks / edge cases:
  - `ctf_dict` is large and highly stateful; many fields are only valid in particular phases (opened readonly dict, writable dict, link target, dedup output, archive cache).
  - Numerous fields are raw pointers into rebased/mmap’d buffers; code that reallocates or upgrades CTF data must refresh all dependent cached pointers.
  - Several hash/set members own keys/values differently; lifetime rules matter.
- Study notes:
  - The comment blocks on `ctf_dedup_t` are especially useful for understanding terminology and dataflow.
  - `ctf_next_t` is the shared iterator carrier for types, enums, dynhashes, dynsets, and archives; most `_next()` APIs validate iterator provenance via `ctn_iter_fun` and `cu`.
