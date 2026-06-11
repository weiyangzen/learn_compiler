# Research: sources/bpf-next/include/linux/device-mapper.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device-mapper.h`
- Purpose: principal public/internal API for device-mapper targets, tables, and mapped devices.
- Important symbols/config: queue modes, `struct target_type`, `struct dm_target`, `struct dm_dev`, constructor/destructor/map/endio callback typedefs, target feature bits, table creation/completion/swap APIs, mapped-device lifecycle, zone-reporting hooks, early boot creation, parsing helpers, and DM logging macros.
- Dependencies/integration: integrates block layer (`bio`, `request`, queues, zoned devices, crypto, dax), module registration, ioctl path forwarding, and target-specific table parsing. This is the contract every DM target implementation must satisfy.
- Risks/study notes: callback semantics are nontrivial: map/endio return codes have multiple meanings, and request-based versus bio-based paths diverge. Many booleans in `struct dm_target` are core/target coordination flags with strict semantics (`flush_bypasses_map`, `accounts_remapped_io`, `needs_bio_set_dev`). Since the struct exposes these flags directly, out-of-tree targets can break subtle invariants easily.
