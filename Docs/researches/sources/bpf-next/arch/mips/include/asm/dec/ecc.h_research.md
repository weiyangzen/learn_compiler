# Research: sources/bpf-next/arch/mips/include/asm/dec/ecc.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/ecc.h`
- Purpose: common DECstation/DECsystem ECC register definitions and handler prototypes for KN02/KN03/KN05-class systems.
- Important symbols/config: `KN0X_EAR_*` and `KN0X_ESR_*` bitfields describing error address and syndrome registers; kernel prototypes for init, bus-error handler, and interrupt handler.
- Dependencies/integration/risk: non-assembler portion depends on `linux/interrupt.h` and `struct pt_regs`. Integration is low-level machine-check/error handling; risk is register semantics such as write-to-clear and frozen syndrome state, which drivers/handlers must honor.
