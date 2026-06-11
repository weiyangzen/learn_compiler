# Research: sources/bpf-next/arch/mips/include/asm/abi.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/abi.h`
Purpose: describes per-ABI signal-frame and VDSO operations. Key symbols: `struct mips_abi`, `setup_frame`, `setup_rt_frame`, `restart`, sigcontext offset fields, `vdso`. Dependencies/integration: used by signal delivery/restart logic and VDSO selection. Risks/study: offset fields must stay aligned with actual sigcontext layouts.
