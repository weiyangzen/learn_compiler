# Research: sources/binutils-gdb/libctf/ctf-inlines.h

Source group: `group-000514-6adc5d1e3845`
Grouped report: `Docs/researches/groups/group-000514-6adc5d1e3845_research.md`

## `sources/binutils-gdb/libctf/ctf-inlines.h`
- Purpose: small inline helpers layered on top of `ctf-impl.h`, mainly to reduce casts/boilerplate and centralize tiny error helpers.
- Important symbols:
  - `ctf_get_ctt_size`: inline dispatch to version-specific `ctf_dictops`.
  - `ctf_forwardable_kind`: recognizes forward-declarable kinds (`STRUCT`, `UNION`, `ENUM`).
  - Const-friendly wrappers: `ctf_dynhash_cnext_sorted`, `ctf_dynhash_cnext`, `ctf_dynhash_cinsert`, `ctf_dynset_cnext`, `ctf_dynset_cinsert`.
  - Error helpers: `ctf_assert_internal`, `ctf_set_errno`, `ctf_set_typed_errno`.
- Dependencies: requires `ctf-impl.h` inclusion order; hard-fails if `_libctf_malloc_` is not defined.
- Integration role:
  - Used throughout the codebase to hide `void *` casts around hash APIs and to keep error propagation consistent.
  - `ctf_set_errno`/`ctf_set_typed_errno` are the standard way to write `fp->ctf_errno` while returning the library’s expected sentinel values.
- Risks / edge cases:
  - `ctf_set_errno` always returns `-1`, while `ctf_set_typed_errno` returns `CTF_ERR`; callers must use the right one for `int` vs `ctf_id_t` APIs.
  - `ctf_assert_internal` can call a failure handler even in non-debug builds, so assertions are part of normal defensive behavior.
- Study notes:
  - This file is small but semantically important because many functions rely on its return-value conventions.
