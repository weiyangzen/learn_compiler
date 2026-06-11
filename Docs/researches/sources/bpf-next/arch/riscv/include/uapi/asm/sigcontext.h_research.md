# Research: sources/bpf-next/arch/riscv/include/uapi/asm/sigcontext.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/sigcontext.h`
Signal-context ABI definitions. It declares magic numbers for vector and ZICFISS extension records, `struct __sc_riscv_v_state`, and `struct sigcontext` containing GPRs plus FP-or-extension union. Integration role is signal delivery/return ABI with forward-extensible extension records.
