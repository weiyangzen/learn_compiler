# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_mod_patch.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_mod_patch.c`
- Purpose: livepatch module targeting a function provided by another loadable module, `test_klp_mod_target`.
- Key symbols: target old symbol `test_klp_mod_target_show`; object name `"test_klp_mod_target"`.
- Dependencies: livepatch API, `seq_file`.
- Integration role: exercises module-to-module patching rather than vmlinux patching.
- Risks/study notes: depends on symbol name stability in the target module and on that function being patchable.
