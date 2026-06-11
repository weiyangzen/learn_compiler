# Research: sources/binutils-gdb/libctf/ctf-create.c

Source group: `group-000513-ca6435c6962d`
Grouped report: `Docs/researches/groups/group-000513-ca6435c6962d_research.md`

## `sources/binutils-gdb/libctf/ctf-create.c`
Purpose: Mutable CTF dictionary construction, rollback, and type-copying logic.

- Important symbols:
  - Dictionary lifecycle/state: `ctf_create`, `ctf_update`, `ctf_snapshot`, `ctf_rollback`, `ctf_discard`.
  - Dynamic definition tables: `ctf_dtd_insert/delete/lookup`, `ctf_dvd_insert/delete/lookup`.
  - Type builders: `ctf_add_integer/float/pointer/array/function/struct/union/enum/forward/typedef/unknown/slice/...`.
  - Member/enumerator/variable/symbol helpers: `ctf_add_member_offset`, `ctf_add_enumerator`, `ctf_add_variable`, `ctf_add_func_sym`, `ctf_track_enumerator`.
  - Cross-dict cloning: `ctf_add_type`, `ctf_add_type_internal`, `ctf_add_type_mapping`, `ctf_type_mapping`.
- Dependencies:
  - Heavy user of `ctf-impl.h` internals: dynamic hashes/lists, string reference tracking, type encoding/layout helpers, parent/child type-space macros.
- Integration role:
  - This is the core mutation API used by emit/link/dedup flows to synthesize CTF output.
  - Rollback/snapshot support enables speculative assembly and conflict recovery.
  - Type mapping cache avoids recursive duplication when copying graphs across dicts.
- Risks:
  - Many paths manipulate both dynamic hashes and reference-counted/movable strings; leaks or stale refs are easy failure modes.
  - Parent/child type-space handling is subtle, especially when adding members or copying referenced types.
  - `ctf_add_type_internal` has deep recursive semantics and many compatibility exceptions, especially around forwards, slices, enums, and typedef conflicts.
  - Incomplete/unrepresentable types are intentionally tolerated in some places; consumers must understand when structure size/alignment becomes approximate.
- Study notes:
  - `ctf_add_generic` is the common allocator/gatekeeper: type-ID exhaustion, name clashes, and ptrtab growth all funnel through it.
  - Forward promotion is central: later struct/union/enum definitions can reuse prior forward entries rather than creating fresh types.
