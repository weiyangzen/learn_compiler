# Research: sources/bpf-next/arch/sh/include/mach-kfr2r09/mach/romimage.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-kfr2r09/mach/romimage.h`
KFR2R09 ROM-image header: same assembler boot-script/cache-jump pattern as EcoVec, but the C-side `mmcif_update_progress()` remains empty. It is a board customization hook with no runtime logic unless included in boot-image assembly.
