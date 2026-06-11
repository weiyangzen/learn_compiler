# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_demo.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_demo.c`
- Purpose: livepatch module whose main job is callback observability rather than functional patching.
- Key symbols: module param `pre_patch_ret`; `callback_info()`, `pre_patch_callback`, `post_patch_callback`, `pre_unpatch_callback`, `post_unpatch_callback`; patch targets include vmlinux, `test_klp_callbacks_mod`, and `test_klp_callbacks_busy`.
- Dependencies: livepatch callback hooks and module state enum.
- Integration role: backbone of callback-ordering and error-path shell tests.
- Risks/study notes: `no_funcs` for some objects means the test is about callback lifecycle even when no code replacement occurs.
