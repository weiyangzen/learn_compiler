# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/ptrace.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ptrace.h`
Purpose: defines PowerPC saved-register layout (`pt_regs`/`user_pt_regs`), ptrace offsets, ptrace request numbers, and hardware breakpoint debug structures. Dependencies/integration: central ABI for signal frames, ptrace, core dumps, perf, and debuggers across PPC32/PPC64; risk/study note: field offsets explicitly correspond to `PT_*` constants, so this header is extremely compatibility-sensitive.
