# Research: sources/bpf-next/include/uapi/linux/can/error.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/error.h`
Defines the payload semantics for CAN error frames. Key content is the error-class bitmask (`CAN_ERR_*`) plus per-byte subcodes for arbitration loss, controller status, protocol violation type/location, transceiver status, and threshold constants for warning/passive/bus-off states. It has no includes because it only exports symbolic constants; it integrates with `CAN_ERR_FLAG` handling from `can.h` and raw/error socket filters. Study note: this file is declarative, so the main risk is misinterpreting which `data[n]` byte a subfield belongs to.
