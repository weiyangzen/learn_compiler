# Research: sources/bpf-next/drivers/usb/host/xhci-caps.h

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-caps.h`
Pure capability-register decode header for xHCI 1.2, defining bit macros for capability length/version, structural parameters (`HCS_*`), host capabilities (`HCC_*`, `HCC2_*`), scratchpad sizing, context size, and register-space offsets (`DBOFF_MASK`, `RTSOFF_MASK`). Integration role is compile-time decoding of capability registers elsewhere in xHCI code; there is no executable logic here beyond macro arithmetic. Study notes: many fields are width-sensitive and combine split bitfields (`HCS_MAX_SCRATCHPAD`), so consumers must read the right capability register image and apply correct endianness.
