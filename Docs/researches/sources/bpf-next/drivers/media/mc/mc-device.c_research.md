# Research: sources/bpf-next/drivers/media/mc/mc-device.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/mc-device.c`
Core media-device implementation: userspace ioctls (`DEVICE_INFO`, entity/link enumeration, topology, setup_link, request alloc), entity registration/unregistration, debugfs request stats, and PCI/USB initialization helpers. Key symbols are `media_device_get_info`, `find_entity`, topology exporters, `media_device_ioctl` table dispatch, `media_device_register_entity`, `media_device_unregister`, and `__media_device_register`; graph mutex protection is central. It integrates as the userspace-facing MC control plane on top of media graph objects and request support; risks are ABI sensitivity, compat-path maintenance, and careful lifetime ordering between devnode, entities, interfaces, and graph-walk structures. Study notes: the registration path and ioctl table are the best anchors for understanding MC core responsibilities.
