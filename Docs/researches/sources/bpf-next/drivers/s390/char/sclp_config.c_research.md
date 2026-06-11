# Research: sources/bpf-next/drivers/s390/char/sclp_config.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_config.c`
- Purpose: handles configuration-management SCLP events and exposes “Open for Business” event injection through sysfs.
- Important symbols: worker items for CPU change and CPU capability change, receiver `sclp_conf_receiver_fn()`, `sclp_ofb_send_req()`, binary sysfs file `event_data` under `/sys/firmware/ofb`.
- Dependencies/integration: registers for `EVTYP_CONFMGMDATA`; schedules `smp_rescan_cpus(false)` or CPU-device `KOBJ_CHANGE` events; uses `sclp_sync_request()` for OFB send.
- Risks/study notes: outbound OFB requests are serialized with a private mutex; code warns if the SCLP receiver mask does not indicate ability to receive the event type, but still attempts the send.
