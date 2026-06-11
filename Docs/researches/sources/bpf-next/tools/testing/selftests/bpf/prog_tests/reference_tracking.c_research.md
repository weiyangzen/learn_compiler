# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/reference_tracking.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/reference_tracking.c`
- Purpose: generic loader test for programs in `test_sk_lookup_kern.bpf.o`, using program names to decide whether load should succeed or fail.
- Key symbols/config: opens iterator object with custom `object_name = "ref_track"` and `relaxed_maps = true`, then for each program opens a fresh object, enables autoload only for that program, and treats names starting with `"err_"` as expected verifier failures.
- Dependencies/integration: libbpf object/program iteration, temporary suppression of libbpf logging during expected failures.
- Risks/study notes: entirely load-time/verifier oriented; no runtime attach. Naming convention is the key contract between BPF source and this harness.
