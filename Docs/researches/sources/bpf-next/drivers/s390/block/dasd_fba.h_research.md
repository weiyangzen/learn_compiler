# Research: sources/bpf-next/drivers/s390/block/dasd_fba.h

Source group: `group-003152-83fefa28f5c3`
Grouped report: `Docs/researches/groups/group-003152-83fefa28f5c3_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_fba.h`

Purpose: FBA protocol/header definitions. It describes the wire-format payloads for FBA define-extent and locate-record commands plus the device-characteristics block read during probe.

Important symbols/configuration:
- `DASD_FBA_MAX_BLOCKS` caps chained block count.
- Wire-format structs: `DE_fba_data`, `LO_fba_data`, `dasd_fba_characteristics`.
- `dasd_fba_characteristics.mode.bits.data_chain` is particularly important because `dasd_fba.c` branches on it to decide whether the device can chain data without reissuing locate-record commands.

Dependencies:
- Used directly by `dasd_fba.c`; depends only on basic kernel integer types.

Integration role:
- This is the FBA-side hardware ABI description. The .c file mostly fills these packed structures and interprets the returned characteristics to choose request-building strategy.

Risks:
- Like the ECKD header, this is protocol-facing packed data; field layout is part of the device contract.
- The bitfield-heavy `mode`/`features` unions are compact but easy to misuse if future code assumes ordinary C layout instead of hardware-defined semantics.

Study notes:
- `DE_fba_data` and `LO_fba_data` are enough to understand most of `dasd_fba.c`.
- Compare this header with `dasd_eckd.h` to see how much simpler FBA’s command model is than ECKD’s.
