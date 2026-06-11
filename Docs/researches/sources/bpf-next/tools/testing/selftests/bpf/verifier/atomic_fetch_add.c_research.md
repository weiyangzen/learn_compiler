# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_fetch_add.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_fetch_add.c`
- Purpose: verifier tests specific to `BPF_ATOMIC_FETCH_ADD`.
- Important symbols/config: smoke tests for 64-bit and 32-bit stack targets, then negative cases for frame-pointer-as-source, uninitialized source/destination regs, and writes into kernel memory from tracing context.
- Dependencies/integration: harness uses `.prog_type`, `.expected_attach_type`, and `.kfunc`/`BPF_TRACE_FENTRY` metadata on the kernel-memory case.
- Risks/study notes: the rejection messages show layering of verifier checks: some failures report address leaks or read-init issues before the more intuitive “cannot modify R10/kernel memory” explanation.
