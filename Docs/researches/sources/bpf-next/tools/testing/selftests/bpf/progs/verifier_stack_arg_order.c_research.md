# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_stack_arg_order.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_stack_arg_order.c`
Purpose: order/robustness tests for `r11` stack-argument loads inside callees and for unreliable BTF-prepared signatures. Important symbols: bad subprogs that read `r11 + 8` after a store or helper call, pruning case `subprog_pruning_call_before_load_6args`, and `subprog_bad_ptr_7args` with an unsupported pointer-type first arg. Dependencies/integration: same stack-arg feature gate plus `__btf_func_path(...)` annotations tying tests to a specific compiled BTF object. Risks/study notes: the verifier enforces that `r11` loads happen before any `r11` store/call in the callee, and even partially prepared BTF arg layouts can still drive stack-arg initialization checks at the call site.
