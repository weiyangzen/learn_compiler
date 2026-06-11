# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/ptrace.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/ptrace.h`
- Purpose/keys: userspace ptrace register offsets, `user_pt_regs`, FP/LSX/LASX/LBT/watch state structs, and `PTRACE_SYSEMU` request codes.
- Deps/role: debugger/core-dump/signal ABI surface.
- Risks/notes: watch-state v1/v2 dual layouts indicate ABI evolution; register layout must match kernel save format where exposed.
