# Research: sources/bpf-next/drivers/md/dm-vdo/data-vio.h

Source group: `group-002084-7b022fff2d35`
Grouped report: `Docs/researches/groups/group-002084-7b022fff2d35_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/data-vio.h`
- Purpose: declares the `data_vio` object model, async operation enums, per-request lock/allocation/compression state, and many thread-routing helper inlines.
- Important symbols/configuration: `enum async_operation_number`, `struct lbn_lock`, `struct block_map_tree_slot`, `struct tree_lock`, `struct zoned_pbn`, compression enums/state, `struct allocation`, `struct reference_updater`, and the large `struct data_vio`. Inline launch/assert helpers cover logical, hash, allocated, duplicate, mapped, new-mapped, journal, packer, CPU, bio, and bio-ack threads.
- Dependencies visible here: `block-map`, `completion`, `constants`, `dedupe`, `logical-zone`, `physical-zone`, `vio`, `wait-queue`, and VDO core state.
- Integration role: this header is the contract tying together all subsystems that participate in a request’s lifecycle. The thread-specific helper inlines are especially important because the implementation routes the same `vdo_completion` through many zones.
- Risks: `struct data_vio` contains many bitfields and partially persistent fields; reuse semantics are subtle because some fields are reset on relaunch and others are intentionally retained. Helper inlines embed thread-affinity assumptions directly into the API surface.
- Study notes: start with the struct layout and comment blocks before reading `data-vio.c`. The inline callback setters are effectively a map of the request pipeline’s execution domains.
