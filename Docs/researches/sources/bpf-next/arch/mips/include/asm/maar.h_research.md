# Research: sources/bpf-next/arch/mips/include/asm/maar.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/maar.h`
MAAR helper API for Memory Accessibility Attribute Registers. The key pieces are the `platform_maar_init()` contract, `write_maar_pair()`, `maar_init()`, `struct maar_config`, and `maar_config()`. Dependencies are CP0 MAAR register helpers and hazard barriers from `mipsregs.h`/`hazards.h`; integration role is safe programming of MAAR ranges, including XPA upper-address handling when enabled. Risks/study notes: address alignment rules are enforced with `BUG_ON()`, and the semantics are very register-format-specific.
