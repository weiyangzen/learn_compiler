# Research: sources/bpf-next/include/linux/hpet.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hpet.h`
- Purpose: register layout and bit definitions for HPET plus minimal allocation helpers.
- Important symbols: MMIO register struct `struct hpet` and nested timer struct, capability/config bit masks, `struct hpet_data`, `hpet_reserve_timer()`, and `hpet_alloc()`.
- Dependencies/integration: extends `uapi/linux/hpet.h`; used by HPET driver/kernel time infrastructure and possibly misc users of timer allocation.
- Risks: `struct hpet` models a hardware MMIO block including flexible-array timers; consumers must map it with correct width/endianness expectations. Timer availability is tracked in a bitmask inside `hpet_data`.
- Study notes: this is mostly a hardware register map plus a small resource-tracking wrapper.
