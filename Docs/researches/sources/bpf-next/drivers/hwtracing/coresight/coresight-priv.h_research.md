# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-priv.h

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-priv.h`
- Purpose: internal CoreSight-private shared header containing common register offsets, small helper structs, inline lock/unlock primitives, common macros, and private API declarations used across drivers.
- Important symbols: management-register offsets (`CORESIGHT_*`), claim protocol constants, exclusion mode bits (`ETM_MODE_EXCL_*`), simple sysfs register attribute helpers (`coresight_simple_reg32/64`), `struct cs_buffers`, `CS_LOCK()`/`CS_UNLOCK()`, AMBA ID convenience macros (`CS_AMBA_ID*`), and many private framework prototypes.
- Dependencies: generic IO accessors, PM runtime, CoreSight public headers, and AMBA UCI structures.
- Integration role: central glue layer. Most drivers in this subset depend on it for claim/unlock sequences, simple `mgmt` sysfs registers, sink-buffer representation for perf, and shared helper declarations.
- Risks: `CS_LOCK/CS_UNLOCK` are low-level raw register writes with barriers and assume the target implements a standard lock access register; misuse on inaccessible/unclocked hardware would be fragile.
- Study notes: the `coresight_simple_reg*` macros synthesize per-attribute metadata by embedding offsets into attribute wrapper structs; that pattern is reused by replicator/TMC/STM mgmt groups.
