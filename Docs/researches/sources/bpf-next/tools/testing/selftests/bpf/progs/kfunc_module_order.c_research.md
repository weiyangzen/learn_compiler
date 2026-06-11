# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_module_order.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_module_order.c`
Purpose: verifies that module kfunc lookup works regardless of call order. `call_kfunc_xy` and `call_kfunc_yx` just expect the two ksyms to return matching `'x'`/`'y'` bytes. Integration role: this is a compact linker/registration-order smoke test.
