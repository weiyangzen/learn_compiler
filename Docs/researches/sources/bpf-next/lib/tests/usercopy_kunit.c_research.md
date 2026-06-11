# Research: sources/bpf-next/lib/tests/usercopy_kunit.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/usercopy_kunit.c`
Purpose: KUnit coverage for usercopy primitives and adjacent helpers: `copy_to_user`, `copy_from_user`, `get_user`, `put_user`, `check_zeroed_user`, and `copy_struct_from_user`. It validates both legitimate and intentionally invalid kernel/userspace crossings.

Important symbols/config: `usercopy_test_priv` stores a kernel buffer and a user mapping created by `kunit_vm_mmap()`. `TEST_U64` is selectively enabled by architecture/MMU rules because 32-bit support for 64-bit `get_user/put_user` is inconsistent.

Dependencies/integration: depends on MMU-backed user mappings, uaccess APIs, KUnit, and architecture address-space semantics. `usercopy_test_init()` is critical: it skips entirely on non-MMU systems and prepares the user VMA used by all cases.

Risks/study notes: invalid-copy tests are intentionally conservative and skip some explosive cases under SMAP/PAN-style protections. The most ABI-relevant checks are zero-on-failure behavior for `copy_from_user` and size-compatibility semantics in `copy_struct_from_user`.
