# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-livepatch.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-livepatch.sh`
- Purpose: broad functional test of livepatch loading/unloading, stacking, atomic replace, and module-targeted patching.
- Key symbols: modules `test_klp_livepatch`, `test_klp_syscall`, `test_klp_callbacks_demo`, `test_klp_atomic_replace`, `test_klp_mod_target`, `test_klp_mod_patch`.
- Dependencies: livepatch sysfs, `/proc/cmdline`, `/proc/meminfo`, `/proc/test_klp_mod_target`, and standard helper functions.
- Integration role: high-level smoke/regression suite for core livepatch workflows visible to users.
- Risks/study notes: the “atomic replace” section checks module count by globbing `$SYSFS_KLP_DIR/*`, so unexpected directory entries would distort expectations.
