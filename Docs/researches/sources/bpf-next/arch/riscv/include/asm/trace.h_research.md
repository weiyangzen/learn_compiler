# Research: sources/bpf-next/arch/riscv/include/asm/trace.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/trace.h`
Tracepoint definitions for SBI calls and returns. It declares conditional `sbi_call` and `sbi_return` events excluding HSM traffic, and sets up the trace include path. Integration role is observability of firmware calls; risk is trace ABI stability once tools depend on event fields.
