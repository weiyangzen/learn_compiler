# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_ioctl.h

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_ioctl.h`
- Purpose: Userspace ioctl ABI and structure definitions for the VCHIQ character device.
- Key symbols: `VCHIQ_IOC_MAGIC`, handle sentinel `VCHIQ_INVALID_HANDLE`, ioctl payload structs for service creation, message queueing, bulk transfer, completion dequeue, config query, service options.
- Dependencies: public `<linux/raspberrypi/vchiq.h>` types such as `enum vchiq_reason`, `struct vchiq_header`, `enum vchiq_bulk_mode`, `struct vchiq_config`.
- Integration role: shared contract between userspace libraries/tools and `vchiq_dev.c`.
- Risks/study notes: pointer-bearing structs make native vs compat layout important; the ioctl numbers and field ordering are ABI-stable and must stay synchronized with compat translations.
