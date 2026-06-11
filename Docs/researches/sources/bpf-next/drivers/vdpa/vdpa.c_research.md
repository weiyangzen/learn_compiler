# Research: sources/bpf-next/drivers/vdpa/vdpa.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa.c`
Purpose: core vDPA bus implementation plus generic netlink management/control plane. It provides device allocation/registration, management-device registration, bus probe/remove hooks, locking, and userspace-visible netlink commands for listing, creating, deleting, querying, and configuring vDPA devices.

Important symbols/configuration: global `vdpa_dev_lock` serializes management/device operations; `__vdpa_alloc_device()` initializes `struct vdpa_device`; `_vdpa_register_device()` and `_vdpa_unregister_device()` are lock-held variants used by management callbacks; `vdpa_mgmtdev_register()` populates the management-device list; netlink handlers implement `MGMTDEV_GET`, `DEV_NEW`, `DEV_DEL`, `DEV_GET`, `DEV_CONFIG_GET`, `DEV_VSTATS_GET`, and `DEV_ATTR_SET`.

Dependencies/integration: all vendor drivers in this subset register `vdpa_mgmt_dev` and/or `vdpa_device` through this core. It depends on generic netlink, virtio device IDs/config structs, and the per-device `vdpa_config_ops`.

Risks: create/delete flows assume drivers obey locking contract when using `_vdpa_*` helpers; feature/config access may trigger implicit feature setup (`vdpa_get_config_unlocked()` calls `vdpa_set_features_unlocked(vdev, 0)` if needed); netlink feature validation is partly class-specific and can reject ambiguous multi-class management devices; `vdpa_mgmtdev_unregister()` deletes all child devices while holding the global write lock.

Study notes: this file is the control-plane backbone. Vendor drivers mostly plug into `vdpa_mgmt_dev` and `vdpa_config_ops`; the bus and netlink policy live here.
