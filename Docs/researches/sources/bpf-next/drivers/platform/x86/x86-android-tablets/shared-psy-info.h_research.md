# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/shared-psy-info.h

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/shared-psy-info.h`
Purpose: shared declarations for the battery/charger support objects defined in `shared-psy-info.c`. Important symbols: externs for supplier arrays, software nodes, generic battery node groups, `bq24190_pdata`, `bq24190_modules`, and `int3496_pdevs`. Dependencies: forward declarations only; it deliberately avoids pulling in full subsystem headers beyond incomplete types. Integration role: provides the stable interface consumed by board-description files like `lenovo.c` and `other.c`. Risks: minimal by itself; mismatches between declarations and definitions would be caught at link time. Study notes: this header defines the reuse boundary for power-supply metadata across the x86-android-tablets subdirectory.
