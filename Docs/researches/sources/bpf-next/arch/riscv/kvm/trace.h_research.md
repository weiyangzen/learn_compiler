# Research: sources/bpf-next/arch/riscv/kvm/trace.h

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/trace.h`
- Purpose: tracepoint definitions for guest entry and exit.
- Important symbols: `TRACE_EVENT(kvm_entry)` records guest PC from `vcpu->arch.guest_context.sepc`; `TRACE_EVENT(kvm_exit)` records `sepc/scause/stval/htval/htinst` from `struct kvm_cpu_trap`.
- Dependencies: standard Linux tracepoint framework and inclusion model via `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE`.
- Integration role: included with `CREATE_TRACE_POINTS` in `vcpu.c`, providing the run-loop trace hooks around guest entry/exit.
- Risks/study notes: only two tracepoints are defined here; the include guard comment has a typo (`_TRACE_RSICV_KVM_H`) but the actual macro logic is correct.
