# Research: sources/bpf-next/drivers/macintosh/adb-iop.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/adb-iop.c`
- Purpose: ADB controller backend for machines using the IOP-based ISM transport.
- Important symbols/config: global request queue (`current_req`, `last_req`), `adb_iop_state`, `adb_iop_driver`, autopoll state `autopoll_devs`/`autopoll_addr`.
- Dependencies/integration: plugs into the generic ADB core via `struct adb_driver`; relies on IOP messaging/listener APIs and delivers autopoll data with `adb_input()`.
- Risks/study notes: state is global and protected only with interrupt disable sections; synchronous sends busy-poll by repeatedly calling `adb_iop_poll()`.
