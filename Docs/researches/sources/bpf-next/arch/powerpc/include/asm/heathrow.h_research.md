# Research: sources/bpf-next/arch/powerpc/include/asm/heathrow.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/heathrow.h`
- Purpose: register offsets and feature bits for Apple “Heathrow” I/O controller chips.
- Important symbols: offsets like `HEATHROW_FCR`, `HEATHROW_MBCR`, `HEATHROW_AUX_CNTL_REG`; feature bits `HRW_*`; default boot-enables `HRW_DEFAULTS`; GPIO `HRW_GPIO_MODEM_RESET`.
- Dependencies/integration: used by platform code managing media bay, IDE, SCC, sound, BMAC, and other Heathrow-controlled functions.
- Risks/study notes: several bits are marked undocumented or uncertain in comments, so hardware behavior may rely on empirical knowledge.
