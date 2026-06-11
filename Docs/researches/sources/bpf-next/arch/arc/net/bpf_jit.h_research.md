# Research: sources/bpf-next/arch/arc/net/bpf_jit.h

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/net/bpf_jit.h`
Purpose: backend contract between architecture-independent ARC JIT core and the ARCv2 backend. Important content includes `ARC_ADDR`, temporary register index `JIT_REG_TMP`, `BUF()` for nullable emission buffers, the full backend function prototype set, and the internal jump-condition enum `ARC_CC`. Dependencies are Linux BPF core headers and `CONFIG_ISA_ARCV2`. Integration role: this header defines the abstraction boundary that lets `bpf_jit_core.c` stay architecture-agnostic while `bpf_jit_arcv2.c` provides encoders and calling-convention logic. Study note: the comments around jumps and `BUF()` are important because they explain how dry-run sizing and real emission stay identical.
