# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx_ptr_param.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx_ptr_param.c`
- Purpose: tests inference of multi-level pointer parameters in BTF tracing ctx as plain scalar values.
- Important symbols/config: four short programs for `void **`, `void ***`, `struct file **`, and fexit return `struct file **`; expected log says `R2=scalar()`.
- Dependencies/integration: BTF-enabled `fentry`/`fexit` targets with specific prototype shapes.
- Risks/study notes: important nuance is that pointer-to-pointer ctx slots are not promoted to trusted kernel pointers. This is a type-inference regression guard, not a memory access test.
