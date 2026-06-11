# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/sparsebit.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/sparsebit.c`
- Purpose: implements a 64-bit-index sparse bitset for KVM selftests, optimized for both sparse and mostly-set ranges by storing BST nodes with a 32-bit `mask` plus a contiguous tail `num_after`.
- Important symbols/config: `struct node`, `struct sparsebit`, `MASK_BITS`, `node_find/add/split/reduce/rm()`, query APIs like `sparsebit_next_set()` / `sparsebit_next_clear()`, bulk mutators `sparsebit_set_num()` / `sparsebit_clear_num()`, diagnostics `sparsebit_dump()` and `sparsebit_validate_internal()`. `num_set == 0` is overloaded to mean either none set or all set, disambiguated by `root`.
- Dependencies/integration/risk/study notes: used as a generic range tracker elsewhere in selftests; depends on `test_util.h` assertions and GCC bit builtins. Core risk is invariant fragility: many paths temporarily violate representation rules and rely on `node_reduce()` to restore them, tree balancing is explicitly unhandled, and wraparound edge cases are managed with asserts rather than graceful recovery. Study `node_split()` + `node_reduce()` first, then bulk range ops, then the validator.
