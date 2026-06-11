# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-sysfs.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-sysfs.sh`
- Purpose: checks livepatch sysfs structure, permissions, dynamic values, object patch state, replace flag, and `stack_order`.
- Key symbols: `check_sysfs_rights`, `check_sysfs_value`; modules `test_klp_livepatch`, `test_klp_callbacks_demo`, `test_klp_atomic_replace`, `test_klp_syscall`.
- Dependencies: livepatch sysfs ABI and module side effects.
- Integration role: explicit ABI test for user-visible sysfs contract, not just functional patching.
- Risks/study notes: permission strings are exact; kernel-side sysfs mode changes would break this suite immediately.
