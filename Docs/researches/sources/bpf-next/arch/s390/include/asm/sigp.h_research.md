# Research: sources/bpf-next/arch/s390/include/asm/sigp.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/sigp.h`
Defines SIGP order/condition/status constants and two inline wrappers around the `sigp` instruction: low-level `____pcpu_sigp()` and filtered `__pcpu_sigp()`. It depends on `asm/asm.h` and `union register_pair`; the wrapper only stores status back when the condition code is `SIGP_CC_STATUS_STORED`, so callers must respect that contract.
