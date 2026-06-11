# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_busy.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_busy.c`
- Purpose: target module that can intentionally stall a livepatch transition by keeping a patched workqueue function running.
- Key symbols: module param `block_transition`; `busymod_work_func`; `DECLARE_WORK`; `DECLARE_COMPLETION(busymod_work_started)`.
- Dependencies: workqueue, completion, sleep helpers.
- Integration role: provides the “busy target” for callback/transition timing tests.
- Risks/study notes: uses polling sleep while `block_transition` is true; exit path force-clears the flag to guarantee cleanup.
