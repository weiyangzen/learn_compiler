# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_demo2.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_demo2.c`
- Purpose: second callback-focused livepatch module used for multi-livepatch and replace scenarios.
- Key symbols: same callback pattern as demo1, but only targets vmlinux and has `replace` module param.
- Integration role: simpler stackable/replaceable companion patch for callback tests.
- Risks/study notes: intentionally narrower scope than `test_klp_callbacks_demo.c`; its value is in composability.
