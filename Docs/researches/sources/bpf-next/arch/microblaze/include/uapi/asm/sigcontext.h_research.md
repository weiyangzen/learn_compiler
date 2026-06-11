# Research: sources/bpf-next/arch/microblaze/include/uapi/asm/sigcontext.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/uapi/asm/sigcontext.h`
Signal ABI wrapper: `struct sigcontext` contains `struct pt_regs` plus `oldmask`. It depends on the ptrace layout and is consumed by signal frame build/restore; any register-layout change directly changes signal ABI.
