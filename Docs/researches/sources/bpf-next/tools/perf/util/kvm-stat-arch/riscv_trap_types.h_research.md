# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/riscv_trap_types.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/riscv_trap_types.h`
RISC-V trap/interrupt constants and macro table generator for KVM stat reporting. It encodes the interrupt high-bit convention and enumerates supported IRQ/exception causes. Integration is declarative via `define_exit_reasons_table()`. Risk is low; correctness depends on maintaining parity with the architecture trap definitions.
