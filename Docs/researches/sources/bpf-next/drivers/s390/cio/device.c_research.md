# Research: sources/bpf-next/drivers/s390/cio/device.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/device.c`
Purpose: ccw bus implementation and I/O subchannel driver, covering ccw device creation/registration, online/offline transitions, subchannel event handling, path events, recovery, and orphan migration.

- Important symbols: `io_subchannel_driver` binds `SUBCHANNEL_TYPE_IO`; `ccw_device_set_online()` / `ccw_device_set_offline()` wrap driver hooks plus FSM transitions; `io_subchannel_sch_event()` computes actions like attach, reprobe, disconnect, unregister, or orphan; `ccw_device_sched_todo()` and `ccw_device_todo()` defer register/rebind/unregister/CMF work.
- Sysfs/user surface: ccw device attrs `devtype`, `cutype`, `modalias`, `online`, `cmb_enable`, `availability`; I/O subchannel attrs `logging` and `vpm`.
- Dependencies: device FSM helpers from `device.h`, CHSC logging (`chsc_siosl`), CMF helpers, CSS slow path, path-event delivery from CHP/CHSC, coherent DMA pools for `ccw_device_private->dma_area`.
- Integration role: this is the main glue between subchannel hardware objects and Linux ccw drivers.
- Risks: many paths synchronize across device lock, subchannel lock, reg mutex, and workqueue state; online/offline conflicts are gated only by `private->onoff` and pending-work checks; moving devices between real and pseudo subchannels changes parent references and subchannel enable state.
- Study notes: distinguish subchannel lifetime from ccw-device lifetime; a subchannel can survive while its `ccw_device` is orphaned, detached, reattached, or reprobed.
