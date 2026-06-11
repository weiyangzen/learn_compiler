# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_atomic_replace.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_atomic_replace.c`
- Purpose: livepatch module patching `meminfo_proc_show`, with runtime-configurable `patch.replace`.
- Key symbols: module param `replace`; replacement function `livepatch_meminfo_proc_show`; `klp_func funcs[]`, `klp_object objs[]`, `klp_patch patch`.
- Dependencies: kernel livepatch API and `seq_file`.
- Integration role: used to test ordinary stacked patches versus atomic-replace behavior.
- Risks/study notes: `patch.replace` is assigned in `init`, making one module binary cover two policy modes.
