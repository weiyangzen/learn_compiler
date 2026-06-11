# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_chardev.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_chardev.c`
Userspace miscdevice bridge for ChromeOS ECs. It provides legacy version-string reads, event-queue reads when an MKBP event mask is set, and ioctls for host commands and memory-map reads. Important pieces are `struct chardev_priv`, `cros_ec_chardev_mkbp_event()`, event queue handling, and the `CROS_EC_DEV_IOC*` ioctl switch. It depends on the EC core notifier chain and protocol structs from platform data headers. Risks/study notes: `event_mask` is an `unsigned long`, so `1 << event_type` only tracks as many event classes as machine word width allows; queued events are silently dropped when the bounded page-sized queue fills.
