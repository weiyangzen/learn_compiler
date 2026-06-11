# Research: sources/bpf-next/arch/openrisc/include/asm/spr.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/spr.h`
- Purpose: thin inline asm wrappers for OpenRISC SPR reads/writes.
- Important symbols: `mtspr`, `mtspr_off`, `mfspr`, `mfspr_off`.
- Dependencies/integration: foundational for timer, MMU, cache, interrupt, and SMP code; paired with `spr_defs.h` numeric register constants.
- Risks/study notes: uses `"K"` constraints for immediates; no memory clobbers, so callers must provide ordering where needed.
