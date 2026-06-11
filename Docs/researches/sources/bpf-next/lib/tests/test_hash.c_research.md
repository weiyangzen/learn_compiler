# Research: sources/bpf-next/lib/tests/test_hash.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/test_hash.c`
Purpose: regression tests for integer and string hash helpers from `<linux/hash.h>` and `<linux/stringhash.h>`. It checks equivalence between generic/arch variants and that k-bit hash APIs actually stay within k bits.

Important symbols/config: local generators `xorshift()`, `mod255()`, and `fill_buf()` create deterministic nonzero input; `test_int_hash()` validates `__hash_32`, `hash_32`, and `hash_64`; string-side checks compare `full_name_hash()` with `hashlen_string()`.

Dependencies/integration: depends on optional `HAVE_ARCH__HASH_32` and `HAVE_ARCH_HASH_64` for arch/generic comparison branches. The KUnit suite is also probing coverage quality by OR-ing results across many inputs and expecting all bits to appear.

Risks/study notes: `SIZE=256` makes the substring sweep cubic in work, so this is intentionally nontrivial. The OR-accumulation checks are useful for spotting degenerate hash behavior, not just equality bugs.
