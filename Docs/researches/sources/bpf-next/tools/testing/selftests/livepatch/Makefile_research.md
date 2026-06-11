# Research: sources/bpf-next/tools/testing/selftests/livepatch/Makefile

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/Makefile`
- Purpose: build/run manifest for livepatch selftests.
- Key symbols: `TEST_GEN_FILES := test_klp-call_getpid`, `TEST_GEN_MODS_DIR := test_modules`, script lists in `TEST_PROGS` / `TEST_PROGS_EXTENDED`, `TEST_FILES := settings`.
- Dependencies: `../lib.mk` for common rules; the module subtree is built via `gen_mods_dir`.
- Integration role: defines the full livepatch test suite composition: helper binary, kernel modules, and shell harness scripts.
- Risks/study notes: many shell tests assume root, kmod tooling, sysfs/debugfs, and matching kernel build tree; this Makefile only wires them together.
