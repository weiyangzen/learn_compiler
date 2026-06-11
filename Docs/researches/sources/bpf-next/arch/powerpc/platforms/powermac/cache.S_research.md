# Research: sources/bpf-next/arch/powerpc/platforms/powermac/cache.S

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/cache.S`
- Purpose: low-level cache shutdown paths for PowerMac sleep, PMU-based CPU frequency transitions, and CPU offline. `_GLOBAL(flush_disable_caches)` dispatches to PPC32 implementations or returns immediately on non-`CONFIG_PPC_BOOK3S_32`.
- Important symbols/config: `flush_disable_75x` handles G3/740/7410-era parts; `flush_disable_745x` handles 745x via `CPU_FTR_SPEC7450`. Feature sections gate alternate code with `CPU_FTR_L2CR`, `CPU_FTR_ALTIVEC`, `CPU_FTR_L3CR`.
- Dependencies: relies on SPR/HID/L2CR/L3CR register definitions from `<asm/processor.h>`, `<asm/cputable.h>`, `<asm/feature-fixups.h>`, plus ROM reads at physical `0xfff00000` for displacement flush behavior.
- Integration role: called from sleep/offline assembly paths (`sleep.S`) before relocation is disabled; code is carefully arranged so L2/L3 disable sequences run from L1-only aligned snippets.
- Risks: extremely hardware-revision-specific; comments note known flush bugs on 750FX and 745x. Several sequences depend on exact cache geometry assumptions and ROM accessibility, so changes risk silent corruption or hang.
- Study notes: follow MSR transitions first (`EE`/`DR` off), then HID0/DPM/prefetch shutdown, then L1/L2/L3 flush-disable ordering. The aligned self-branching fragments are there because code fetch must survive while higher caches are being disabled.
