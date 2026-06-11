# Research: sources/bpf-next/drivers/net/can/m_can/m_can.h

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/m_can.h`
Purpose: shared declarations for the M_CAN class driver and glue transports. Important symbols are `enum m_can_lec_type`, MRAM section enum/config structs, `struct m_can_ops`, `struct m_can_tx_op`, and the central `struct m_can_classdev` carrying CAN core state, offload/NAPI/timer state, PM flags, coalescing knobs, TX bookkeeping, MRAM layout, and pinctrl pointers. Integration role: defines the ABI between `m_can.c` and bus-specific backends. Risk/study note: `m_can_classdev` is state-dense, so field ownership by IRQ path, TX path, PM path, and transport callbacks is worth mapping before modifying behavior.
