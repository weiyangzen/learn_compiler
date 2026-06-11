# Research: sources/bpf-next/include/uapi/linux/counter/microchip-tcb-capture.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/counter/microchip-tcb-capture.h`
Purpose: driver-specific companion header defining extension IDs and event-channel numbers for the Microchip TCB capture counter driver. Important symbols: `COUNTER_MCHP_EXCAP_RA`, `COUNTER_MCHP_EXCAP_RB`, and event channels `COUNTER_MCHP_EVCHN_*`. Dependencies/integration: extends the generic `counter.h` model with stable IDs for this one driver’s exposed count, synapse, and capture-register extensions. Risks/study notes: meanings are entirely driver-specific; userspace must combine these constants with the generic component/event model rather than treat them as standalone protocol values.
