# Research: sources/bpf-next/arch/powerpc/include/asm/papr-sysparm.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/papr-sysparm.h`
- Purpose: typed wrapper around PAPR system-parameter RTAS interface.
- Important symbols/config: `papr_sysparm_t`, `mk_papr_sysparm()`, predefined parameter tokens, `struct papr_sysparm_buf`, and alloc/get/set/free APIs.
- Dependencies/integration: bridges kernel code to RTAS/PAPR system-parameter firmware calls, using UAPI token definitions.
- Risks/study notes: buffer layout is firmware work-area ABI, not userspace ABI; symbolic constants map directly to PAPR spec tokens.
