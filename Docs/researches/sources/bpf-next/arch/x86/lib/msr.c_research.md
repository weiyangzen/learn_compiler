# Research: sources/bpf-next/arch/x86/lib/msr.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/msr.c`
- Purpose: Local MSR utility layer for per-CPU MSR storage allocation, safe read/write wrappers, bit flipping, and tracepoint plumbing.
- Important symbols: `msrs_alloc()/msrs_free()`, internal `msr_read()/msr_write()`, `__flip_bit()`, exported `msr_set_bit()` and `msr_clear_bit()`, plus `do_trace_*` wrappers under `CONFIG_TRACEPOINTS`.
- Dependencies/integration: Uses `alloc_percpu()`, `rdmsrq_safe()/wrmsrq_safe()`, `BIT_64()`, and trace definitions from `asm/msr-trace.h`. `EXPORT_SYMBOL_FOR_KVM` shows direct integration with KVM-facing code.
- Risks/study notes: `__flip_bit()` is read-modify-write, so it is not an atomic cross-CPU synchronization primitive. Return value semantics are tri-state: error, no change, or successful hardware-accepted update.
