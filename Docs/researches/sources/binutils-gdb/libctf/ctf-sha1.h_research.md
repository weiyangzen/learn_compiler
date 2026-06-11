# Research: sources/binutils-gdb/libctf/ctf-sha1.h

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/ctf-sha1.h`
- Header-only thunk layer that re-exports the internal SHA-1 implementation under libctf names.
- Defines `CTF_SHA1_SIZE` as `41`, aliases `ctf_sha1_t` to `struct sha1_ctx`, and provides inline `ctf_sha1_init()`/`ctf_sha1_add()`. Integration role is ABI insulation for callers; risk is mainly that all semantics come from imported `sha1.h`.
