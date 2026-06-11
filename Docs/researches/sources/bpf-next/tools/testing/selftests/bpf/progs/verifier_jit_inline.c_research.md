# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jit_inline.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jit_inline.c`
Minimal JIT inlining smoke test for `bpf_get_current_task()` in an `fentry` program. The only important symbol is `inline_bpf_get_current_task()`, annotated with architecture-specific `__jited` patterns proving the helper becomes direct task-register access on x86_64 and arm64. Its integration role is ABI/codegen validation for a specific helper lowering; risk is architecture drift in emitted instructions.
