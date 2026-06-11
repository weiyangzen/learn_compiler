# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_ldsx_insn.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_ldsx_insn.c`
- Purpose: validates signed-extension behavior for load instructions across map values, probed memory, and BPF context fields.
- Key symbols: `test_map_val_and_probed_memory()`, `test_ctx_member_sign_ext()`, `test_ctx_member_narrow_sign_ext()`; BPF status comes from `bss` fields like `done1`, `ret1`, `int_member`, `set_optlen`, `set_mark`.
- Execution path: selectively autoloads only needed programs, skips if `rodata->skip` is set, then uses module-triggered reads, cgroup getsockopt attach, or `bpf_prog_test_run_opts()` with `__sk_buff` context to exercise sign extension.
- Dependencies/integration: uses `trigger_module_test_read()`, cgroup helpers, `pkt_v4` packet fixture, and skeleton programs `_getsockopt`/`_tc`.
- Risks/study notes: heavily environment-dependent on kernel support flagged by `skip`; assertions check both control flow (`done*`) and sign-extended values (`-1`, `-2`).
