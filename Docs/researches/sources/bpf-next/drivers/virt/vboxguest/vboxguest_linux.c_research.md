# Research: sources/bpf-next/drivers/virt/vboxguest/vboxguest_linux.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_linux.c`
- Purpose: Linux-specific VirtualBox guest PCI driver plus misc char devices and input device integration.
- Important symbols: `vbg_pci_probe/remove`, `vbg_misc_device_ioctl`, `vbg_misc_device_open`, `vbg_misc_device_user_open`, `vbg_linux_mouse_event`, `vbg_get_gdev/vbg_put_gdev`.
- Dependencies: PCI core, miscdevice layer, input subsystem, and `vboxguest_core.h`; uses `vbg_core_init`, `vbg_core_ioctl`, and `vbg_core_isr`.
- Integration role: binds the VirtualBox PCI VMMDev (`vendor 0x80ee`, `device 0xcafe`), validates and maps MMIO/IO resources, registers `/dev/vboxguest` and `/dev/vboxuser`, and exposes host metadata via sysfs attributes.
- Risks: `vbg_misc_device_ioctl` trusts the user-provided header enough to size allocations before deeper command validation, so correctness depends on downstream size checks; the global `vbg_gdev` singleton means multiple VMMDev instances are rejected.
- Study notes: requestor flags are derived from uid/group and differ for the user-open device node via `VMMDEV_REQUESTOR_USER_DEVICE`; VMMDEV request ioctls are specially allocated with `vbg_req_alloc` so buffers stay below 4G physical space.
