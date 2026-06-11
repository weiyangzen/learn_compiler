# Research: sources/bpf-next/lib/tests/randstruct_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/randstruct_kunit.c`
- Purpose: verifies layout randomization and initializer correctness for `CONFIG_RANDSTRUCT`.
- Important symbols: macro families `DO_MANY_MEMBERS`, `check_pair`, `check_mismatch`; paired touched/untouched structs such as `randstruct_shuffled`, `randstruct_funcs_shuffled`, `randstruct_mixed_shuffled`, and container structs holding randomized members.
- Dependencies/config: KUnit plus compiler/layout attributes `__randomize_layout` and `__no_randomize_layout`; runtime gate in `randstruct_test_init()` skips when `CONFIG_RANDSTRUCT` is off.
- Integration role: compares `offsetof()` patterns between randomized and fixed structs, then validates named/unnamed designated initializers and whole-struct copy initializers preserve member values despite shuffled layout.
- Risks/study notes: “layout differs” tests can theoretically fail by chance if shuffle matches original order; deep function-pointer case is skipped for Clang due to a referenced LLVM issue.
