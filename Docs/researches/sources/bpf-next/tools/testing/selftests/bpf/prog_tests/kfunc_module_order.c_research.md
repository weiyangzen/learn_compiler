# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfunc_module_order.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfunc_module_order.c`
Purpose: verifies kfunc resolution/order across two separately loaded kernel modules. Important symbols are `load_module("bpf_test_modorder_x.ko")`, `load_module("bpf_test_modorder_y.ko")`, skeleton `kfunc_module_order`, and `test_run_prog()` for `call_kfunc_xy` and `call_kfunc_yx`. Dependencies: testing helpers for module load/unload and the corresponding kernel modules. Risks/study notes: entirely dependent on module availability and intended to catch ordering-dependent BTF/kfunc resolution bugs.
