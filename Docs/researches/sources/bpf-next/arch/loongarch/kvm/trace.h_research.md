# Research: sources/bpf-next/arch/loongarch/kvm/trace.h

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/kvm/trace.h`
- Purpose: declares LoongArch KVM tracepoints for vCPU transitions, exits, auxiliary state management, IOCSR accesses, and VPID changes. `CREATE_TRACE_POINTS` in a C file materializes these definitions.
- Important symbols: `kvm_transition`/`kvm_exit` event classes reduce duplication; exit reason enums add LoongArch-specific pseudo reasons (`IDLE`, `CACHE`, `CPUCFG`, `CSR`); `kvm_aux` logs FPU/LSX/LASX save/restore/enable/disable/discard state.
- Dependencies/integration: uses Linux tracepoint macros from `<linux/tracepoint.h>` and vCPU fields like `vcpu->arch.pc`; included by `vcpu.c` with `TRACE_INCLUDE_PATH/FILE` set for out-of-line trace generation.
- Risks/study notes: string tables must stay aligned with numeric constants; trace payload widths are architecture-sensitive (`unsigned long`, `u64`), so ABI/log formatting matters on 32-bit vs 64-bit builds.
