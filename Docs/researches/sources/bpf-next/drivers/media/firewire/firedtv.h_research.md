# Research: sources/bpf-next/drivers/media/firewire/firedtv.h

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv.h`
- Purpose: shared internal declarations and device state for the FireDTV driver family.
- Important symbols: `struct firedtv_tuner_status` bitfield snapshot decoded from AVC tuner-status descriptor; `enum model_type`; `struct firedtv` aggregating device, DVB stack objects, CA/AVC state, RC state, transport state, and PID channel bookkeeping; cross-file function prototypes.
- Dependencies: extensive Linux DVB/media/input/workqueue/firewire-adjacent types.
- Integration role: central ABI between all `firedtv-*.c` compilation units.
- Risks: large mutable state object with limited encapsulation; bitfields in `firedtv_tuner_status` are layout-sensitive and only safe because producer/consumer are both local C code interpreting already-decoded bytes.
- Study notes: understanding `struct firedtv` is key to following ownership and locking across the subsystem.
