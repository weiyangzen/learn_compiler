# Research: sources/bpf-next/arch/alpha/include/uapi/asm/sigcontext.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/sigcontext.h`
- Purpose: declares Alpha’s `struct sigcontext`, with general registers, FP state, trap arguments, and signal-stack metadata in an OSF/1-shaped layout.
- Dependencies/integration/risk/study notes: this is a frozen signal-frame ABI, not just an internal kernel struct. Mixed `long`, `unsigned long`, and pointer fields mean layout is width-sensitive; comments show compatibility intent was prioritized over minimalism.
