# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-shadow-vars.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-shadow-vars.sh`
- Purpose: validates kernel livepatch shadow variable APIs through a dedicated module and dmesg transcript matching.
- Key symbols: only loads `test_klp_shadow_vars` and compares its address-agnostic log stream.
- Integration role: shell-side verifier for the much richer kernel module logic in `test_klp_shadow_vars.c`.
- Risks/study notes: almost all test meaning is inside the module; this wrapper is just setup and golden-log assertion.
