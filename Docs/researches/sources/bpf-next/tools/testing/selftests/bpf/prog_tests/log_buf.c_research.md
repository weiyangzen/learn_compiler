# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/log_buf.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/log_buf.c`
- Purpose: tests libbpf/kernel verifier/BTF log-buffer routing across object load, per-program load, `bpf_prog_load()`, and `bpf_btf_load()`.
- Important symbols/config: custom `libbpf_print_cb()` accumulates libbpf logs into `libbpf_log_buf`; `obj_load_log_buf()` compares object-level, per-program, and print-callback logs across two rounds; `bpf_prog_load_log_buf()` and `bpf_btf_load_log_buf()` validate `log_level` behavior for good/bad inputs.
- Dependencies/integration: uses `test_log_buf.skel.h`, raw BPF instruction arrays, BTF construction APIs, and libbpf print-hooking via `libbpf_set_print()`.
- Risks/study notes: heavily dependent on exact diagnostic substrings and successful retry behavior; very useful for understanding how libbpf multiplexes object log buffers, per-program log buffers, and fallback print logging.
