# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/st_buddy.bpf.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/st_buddy.bpf.c`
General BPF buddy allocator selftests covering init/destroy, single alloc, alloc/free churn, many live allocations, and alignment guarantees. Important data are fixed size arrays (`segarr`, `ptrs`, size tables) and syscall test entrypoints like `test_buddy_alloc_multiple()` and `test_buddy_alignment()`. It depends on global `buddy`, libarena common/ASAN/buddy headers, and uses `zero`/`can_loop` patterns for verifier compatibility. Risks include large loop bodies, fixed test size coverage rather than exhaustive fragmentation proofs, and dependence on `buddy_destroy()` tolerating live allocations.
