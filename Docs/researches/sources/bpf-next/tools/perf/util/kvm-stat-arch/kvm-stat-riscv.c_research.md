# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-riscv.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-riscv.c`
RISC-V KVM stat backend. It uses `scause` as the exit key, masks off the interrupt flag via `CAUSE_IRQ_FLAG(64)`, and maps remaining values through the trap table from `riscv_trap_types.h`; only `kvm_entry`/`kvm_exit` pairing is supported. Integration role matches ARM64: provide ISA-specific tracepoint names and exit decoding to generic KVM stat. Risk is explicitly noted in code: `xlen` is hard-coded to 64, so 32-bit support is not implemented.
