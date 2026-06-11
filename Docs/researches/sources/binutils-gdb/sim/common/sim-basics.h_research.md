# Research: sources/binutils-gdb/sim/common/sim-basics.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-basics.h`
- Purpose: foundational include layer for the simulator framework’s lightweight types, enums, and common helpers.
- Important symbols: access-map enums (`read_map`, `write_map`, `exec_map`, `io_map`), access bitmasks, `object_disposition`, `transfer_type`, and `port_direction`.
- Dependencies/integration: includes `defs.h`, standard headers, then core simulator headers like `sim/sim.h`, `sim-config.h`, `sim-inline.h`, `sim-types.h`, `sim-bits.h`, `sim-endian.h`, and `sim-utils.h`.
- Risks: `min`/`max` macros are classic double-evaluation macros; `nr_maps` is fixed at `32`, so map-space expansion is compile-time constrained.
- Study notes: this header deliberately stops short of the heavier runtime objects; `sim-base.h` layers those on later.
