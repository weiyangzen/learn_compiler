# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/mmu.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/mmu.h`
- Purpose: selector header choosing the non-hash MMU definition for 44x, e500, or 8xx.
- Important symbols/config: purely Kconfig dispatch through `CONFIG_44x`, `CONFIG_PPC_E500`, `CONFIG_PPC_8xx`.
- Dependencies/integration: all generic non-hash code includes this to obtain the right `mm_context_t`, page-size constants, and register definitions.
- Risks/study notes: no fallback path exists; unsupported configs would fail at include-time, which is intentional.
