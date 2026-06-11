# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/summarization.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/summarization.c`
- Purpose: tests verifier summarization rules for `freplace`, especially side-effect classification (“changes packet data”) and sleepability constraints.
- Important symbols: `test_aux()` loads one selected main program, then loads one replacement with `bpf_program__set_attach_target()` and checks success/failure plus verifier-log substrings; `test_summarization_freplace()` iterates main/replacement compatibility matrices.
- Dependencies: `summarization.skel.h`, `summarization_freplace.skel.h`, libbpf open options with kernel log capture, harness verbosity.
- Integration role: userspace driver for replacement compatibility policy, not packet-processing runtime behavior.
- Risks/study notes: the nested loops use `ARRAY_SIZE(mains)`/`ARRAY_SIZE(replacements)` on 2D arrays, which works only because the first dimension is `2`; the “might_sleep” case is explicitly treated as a temporary skip if sleepable calls are still disallowed.
