# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el1h.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el1h.c`
- Purpose/role: instantiates the template that forces return to `PSR_MODE_EL1h`, which userspace must not request.
- Key symbols/deps/risks: all logic comes from `DEFINE_TESTCASE_MANGLE_PSTATE_INVALID_MODE(1h)` in the shared template. Study note: this file is mainly a build-time test instantiation.
