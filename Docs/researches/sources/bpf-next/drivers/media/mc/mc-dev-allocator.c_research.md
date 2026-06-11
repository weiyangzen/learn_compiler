# Research: sources/bpf-next/drivers/media/mc/mc-dev-allocator.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/mc-dev-allocator.c`
Implements a global, refcounted media-device allocator keyed by `struct device *`, mainly for shared USB media-device instances. Important symbols are `struct media_device_instance`, global `media_device_list`, `__media_device_get`, `media_device_usb_allocate`, and `media_device_delete`; module references are managed when multiple owners share one media device. It integrates above `media_device_init/register` to deduplicate MC devices for the same physical USB device; risks are global-list lifetime complexity, owner-module refcount coupling, and reliance on callers obeying the lock/ownership model. Study notes: read together with `mc-device.c`’s `__media_device_usb_init`.
