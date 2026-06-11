# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_testmod.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_testmod.c`
- **Purpose:** Large multifunction selftest kernel module exposing hooks, tracepoints, kfuncs, struct_ops types, sysfs endpoints, and helper behaviors used across many BPF selftests.
- **Key symbols/config:** Numerous exported or `__bpf_kfunc` symbols for argument passing, refcounting, dynptr, RCU, socket ops, implicit args, iterators, trampoline counting, and context checks; trace/sysfs entrypoints `bpf_testmod_test_read`, `bpf_testmod_test_write`, optional x86_64 uprobe support; multiple `bpf_struct_ops` registrations (`bpf_bpf_testmod_ops`, `bpf_testmod_ops2/3`, `testmod_st_ops`, `testmod_multi_st_ops`).
- **Dependencies/integration/risk notes:** Deeply integrated with kernel BTF/BPF infrastructure: `register_btf_kfunc_id_set`, `register_bpf_struct_ops`, destructor kfunc registration, tracepoints, kthreads/irq_work/tasklets, socket APIs, sysfs. This is a central test harness, so study should focus on how it encodes verifier expectations through BTF flags (`KF_ACQUIRE`, `KF_RELEASE`, `KF_SLEEPABLE`, `KF_IMPLICIT_ARGS`, etc.) and how specific helpers intentionally model valid/invalid verifier cases. Risk is complexity: many behaviors are test-only and intentionally odd (always failing sysfs read/write, synthetic pointer returns, manual trampoline setup).
