# Research: sources/bpf-next/include/uapi/linux/auto_dev-ioctl.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/auto_dev-ioctl.h`
- Purpose: richer autofs device ioctl ABI for mount-point control through the `autofs` misc device.
- Important symbols/configuration: version constants, argument structs (`args_protover`, `openmount`, `timeout`, etc.), master envelope `struct autofs_dev_ioctl` with trailing `path[]`, helper `init_autofs_dev_ioctl()`, command enum, and `AUTOFS_DEV_IOCTL_*` encodings.
- Dependencies/integration: builds directly on `auto_fs.h` packet/ioctl concepts and reuses `AUTOFS_IOCTL`.
- Risks: variable-size struct with trailing path means callers must size buffers exactly; command-specific union members require correct dispatch; version fields must be initialized.
- Study notes: this is the modern, multiplexed autofs control ABI, whereas `auto_fs.h` carries older direct ioctls and daemon packets.
