# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_crypto.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_crypto.c`
- Purpose/role: benchmark harness for BPF crypto helpers/programs, measuring encrypt/decrypt throughput via `bpf_prog_test_run_opts()`.
- Key symbols/deps/risks: `crypto_args` configures payload length and cipher; `crypto_setup()` opens `crypto_bench.skel.h`, sets key/cipher/BSS fields, runs a setup program, and prepares random input; producer repeatedly test-runs the selected encrypt/decrypt program. Study note: this benchmark avoids attach points entirely and uses direct prog invocation.
