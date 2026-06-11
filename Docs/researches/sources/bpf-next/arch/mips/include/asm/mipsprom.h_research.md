# Research: sources/bpf-next/arch/mips/include/asm/mipsprom.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mipsprom.h`
Purpose: legacy PROM call number definitions plus `prom_getenv()` declaration. It enumerates dozens of firmware service IDs (`PROM_RESET`, `PROM_EXEC`, I/O, cache, env, parser, NV storage, etc.) that form a numeric ABI with monitor firmware; dependencies are minimal. Integration is old-style PROM interaction code during early boot or firmware handoff; risk is that many entries are marked `XXX`, so semantics are intentionally underdocumented in this header.
