# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-registers.h

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-registers.h`
Large hardware register and bitfield catalog for the Mali-C55 ISP, covering common registers, ping/pong config space, metering/statistics blocks, writer/scaler paths, and capability bits. Important symbols include interrupt IDs, config-space offsets/sizes, global capability flags (`MALI_C55_GPS_*`), writer mode enums, and all mask/shift macros used throughout the driver. Integration role is ABI-critical: all runtime programming flows depend on these constants matching hardware. Risks/study notes: there are a few details worth double-checking, such as `MALI_C55_AEXP_IHIST_DISABLE` reusing the same shift as AEXP_HIST and the mixed-case `MALI_c55_MESH_STRENGTH_MASK`, because small macro-definition mistakes here propagate everywhere.
