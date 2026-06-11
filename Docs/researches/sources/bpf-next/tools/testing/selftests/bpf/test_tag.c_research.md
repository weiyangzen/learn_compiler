# Research: sources/bpf-next/tools/testing/selftests/bpf/test_tag.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_tag.c`
- Purpose: verifies that kernel-reported BPF program tags match a userspace SHA-256-derived tag over the raw instruction stream.
- Important symbols/config:
  - Global `prog[BPF_MAXINSNS]`.
  - Generators: `bpf_gen_imm_prog()` and `bpf_gen_map_prog()`.
  - `tag_from_fdinfo()` reads `/proc/<pid>/fdinfo/<fd>` and parses `prog_tag`.
  - `tag_from_alg()` computes the digest via `AF_ALG` `sha256`.
  - `do_test()` loads many program lengths and compares the first 8 bytes of the hash/tag.
- Dependencies:
  - libbpf loading helper `bpf_test_load_program()` from `testing_helpers.h`.
  - Kernel `AF_ALG` hashing socket API.
- Integration role: checks consistency of kernel BPF tag generation against the instruction image userspace sees/constructs.
- Risks:
  - Test assumes `prog_tag` format and hash truncation semantics are stable.
  - `srand(time(NULL))` in `bpf_gen_imm_prog()` makes instruction sequences nondeterministic across runs, though only equality between two tag sources matters.
  - Uses `assert()` heavily; any environment mismatch aborts immediately.
- Study notes:
  - The map-program path resets map-FD-containing instructions after load, implying the digest comparison is over the finalized pre-load instruction sequence, not a map-fd-patched residual buffer.
