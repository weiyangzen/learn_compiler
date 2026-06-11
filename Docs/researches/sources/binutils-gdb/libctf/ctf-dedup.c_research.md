# Research: sources/binutils-gdb/libctf/ctf-dedup.c

Source group: `group-000513-ca6435c6962d`
Grouped report: `Docs/researches/groups/group-000513-ca6435c6962d_research.md`

## `sources/binutils-gdb/libctf/ctf-dedup.c`
Purpose: Deduplicate CTF type graphs across multiple inputs, detect name conflicts, decide shared-vs-per-CU placement, emit merged outputs, and maintain input→output type mappings.

- Important symbols:
  - Hashing/conflict detection: `ctf_dedup`, `ctf_dedup_hash_type`, `ctf_dedup_rhash_type`, `ctf_dedup_detect_name_ambiguity`, `ctf_dedup_mark_conflicting_hash`.
  - Setup/teardown: `ctf_dedup_init`, `ctf_dedup_fini`, `ctf_dedup_atoms_init`.
  - Emission traversal: `ctf_dedup_walk_output_mapping`, `ctf_dedup_emit`, `ctf_dedup_emit_type`, `ctf_dedup_emit_struct_members`.
  - Mapping helpers: `ctf_dedup_id_to_target`, `ctf_dedup_maybe_synthesize_forward`, `ctf_dedup_type_mapping`.
  - 32-bit packed-ID support: `id_to_packed_id`, `packed_id_to_input`, `packed_id_to_type`.
- Dependencies:
  - Uses most of libctf’s mutable API (`ctf_add_*`, iterators, hash/set abstractions, SHA1 helpers, link metadata like `ctf_link_input_name`/`ctf_cuname`).
  - Includes `hashtab.h` in addition to libctf internals.
- Integration role:
  - This is the linker-facing merge engine for type repositories.
  - Produces one shared output dict plus optional per-CU child dicts for conflicting or share-duplicated types.
  - Preserves later symbol/section fixups via `ctf_dedup_type_mapping`.
- Risks:
  - Extremely stateful and recursive; correctness depends on many parallel hashes/sets staying consistent (`cd_type_hashes`, `cd_output_mapping`, `cd_citers`, conflict sets, emission hashes).
  - Cycle handling is intentionally approximate by hashing tagged structs/unions as decorated-name stubs in child traversals; wrong assumptions here would cause collisions or over-merging.
  - Emission relies on earlier hashing/conflict decisions being exact; comments explicitly note assertion-style failures if a bad merge slips through.
  - CU-mapping multi-phase behavior and root/non-root normalization are subtle and easy to regress.
- Study notes:
  - The long file comment is essential: it explains the three-phase design better than the code alone.
  - “Conflicted” means “must not be shared globally”, not necessarily “invalid”.
  - Struct members are emitted in a delayed second pass to reduce recursion and handle self-reference cleanly.
