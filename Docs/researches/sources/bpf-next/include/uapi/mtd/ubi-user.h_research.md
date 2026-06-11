# Research: sources/bpf-next/include/uapi/mtd/ubi-user.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/mtd/ubi-user.h`
Userspace ABI for UBI control, device, and volume ioctls: attach/detach, mkvol/rmvol/rsvol/rnvol, update, LEB map/unmap/change, property set, and block-device creation. Key structs are `ubi_attach_req`, `ubi_mkvol_req`, `ubi_rnvol_req`, `ubi_ecinfo_req` with a flexible array, and various packed request structs; the header depends on `<linux/types.h>` and ioctl macros. Integration role is full lifecycle management of UBI devices/volumes; risks are ABI permanence around packed layouts, caller-zeroed padding requirements, flexible-array sizing for erase counters, and subtle semantics like atomic rename and compatibility-only `dtype` fields.
