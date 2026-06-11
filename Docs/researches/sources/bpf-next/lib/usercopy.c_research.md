# Research: sources/bpf-next/lib/usercopy.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/usercopy.c`
Purpose: out-of-line wrappers for usercopy plus the implementation of `check_zeroed_user()`. It centralizes non-inline entry points when arches do not provide inline-only copies.

Important symbols/config: `_copy_from_user`, `_copy_to_user`, and `check_zeroed_user`. `check_zeroed_user()` aligns the start address to machine word boundaries, uses `user_read_access_begin()` plus `unsafe_get_user()`, masks irrelevant leading/trailing bytes, and returns `1/0/-EFAULT`.

Dependencies/integration: depends on uaccess, speculation/instrumentation headers, and word-mask helpers. The KUnit suite in `usercopy_kunit.c` directly targets the semantics implemented here.

Risks/study notes: the function’s contract is intentionally boolean-like with `-EFAULT`, not a byte index. Alignment masking is the key detail: it can safely inspect partial words without false positives outside the requested range.
