# Research: sources/bpf-next/drivers/scsi/fnic/cq_desc.h

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fnic/cq_desc.h`
- Purpose: hardware descriptor ABI for FNIC/Cisco completion queues.
- Important symbols/configuration: `enum cq_desc_types`; 16-byte `struct cq_desc` with `completed_index`, `q_number`, `type_specfic[11]`, `type_color`; bit masks/shifts for type/color/queue/index fields; inline decoder `cq_desc_dec()`.
- Dependencies/integration: intended for queue-processing code elsewhere in FNIC/vNIC sources. Uses little-endian fields and Linux memory barriers.
- Risks/study notes: layout and bitfield masks are hardware-contract sensitive. `cq_desc_dec()` deliberately reads the color bit first and issues `rmb()` before reading the rest, reflecting a producer-consumer rule that hardware writes color last; any fast-path consumer must preserve that ordering discipline.
