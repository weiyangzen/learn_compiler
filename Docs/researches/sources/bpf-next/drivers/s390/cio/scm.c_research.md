# Research: sources/bpf-next/drivers/s390/cio/scm.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/scm.c`
- Purpose: SCM bus and device management for storage-class memory discovered via CHSC and serviced through EADM/AOB infrastructure.
- Important symbols: `scm_driver_register/unregister`, `scm_irq_handler`, `scm_update_information`, `scm_process_availability_information`, `scmdev_setup`, `scmdev_update`.
- Dependencies: generic device/bus model, CHSC SCM info retrieval, EADM AOB request layout, and SCM-specific driver/device structs from `<asm/eadm.h>`.
- Integration role: bus-level layer that enumerates SCM devices, exposes sysfs attributes, and forwards asynchronous completion callbacks to SCM drivers.
- Risks: `scm_add()` updates existing devices by matching physical address only; changes outside `rank`/`oper_state` do not trigger notify logic in `scmdev_update()`. Enumeration loops over CHSC resume tokens and aborts on first allocation/register failure.
- Study notes: this file is mostly device-model plumbing; actual I/O completion is a thin `aob` -> driver callback handoff.
