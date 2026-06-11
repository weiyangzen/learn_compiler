# Research: sources/bpf-next/arch/s390/include/asm/exec.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/exec.h`
Purpose/role: declares `arch_align_stack()`. It is the s390-specific hook for stack-pointer alignment during exec/setup.

Integration/study note: the header is intentionally minimal; the implementation decides the actual ABI alignment policy.
