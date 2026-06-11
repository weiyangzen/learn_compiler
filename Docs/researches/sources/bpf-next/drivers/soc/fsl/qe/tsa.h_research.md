# Research: sources/bpf-next/drivers/soc/fsl/qe/tsa.h

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/tsa.h`
- Purpose: small consumer-facing interface for TSA serial discovery, connection control, info queries, and QE serial-number lookup.
- Important symbols/config: opaque `struct tsa_serial`; `struct tsa_serial_info` with frame-sync rates, bit rates, and slot counts; exported helpers `tsa_serial_get_byphandle()`, `tsa_serial_connect()`, `tsa_serial_get_info()`, `tsa_serial_get_num()`.
- Dependencies/integration: intended for in-kernel clients such as QMC/UCC-adjacent drivers; no private layout is exposed.
- Risks/study notes: header exposes only read-only info and connection primitives, so all policy remains in `tsa.c`; consumers must respect returned slot-count limits when programming downstream tables.
