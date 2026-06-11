# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/snprintf.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/snprintf.c`
- Purpose: positive and negative coverage for BPF-side `bpf_snprintf` format parsing and output generation.
- Important symbols/configuration: expected outputs are compiled into macros; `test_snprintf_positive()` attaches a tracing skeleton and checks BSS buffers/return lengths; `load_single_snprintf()` loads a small one-format skeleton to test verifier acceptance/rejection of format strings.
- Dependencies: `test_snprintf.skel.h`, `test_snprintf_single.skel.h`, `usleep(1)`, and standard string/memory helpers.
- Integration role: splits runtime formatting verification from load-time format validation.
- Risks: some expectations intentionally avoid exact matching because kernel/compiler behavior is unstable (`%pB`, hashed `%p`); the negative tests depend on verifier-side format parser rules.
- Study notes: the 10-byte `fmt` copy in `load_single_snprintf()` is central to the negative cases and mirrors the comment about maximum format length.
