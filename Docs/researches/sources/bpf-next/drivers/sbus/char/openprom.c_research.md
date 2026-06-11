# Research: sources/bpf-next/drivers/sbus/char/openprom.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/openprom.c`
- Purpose: miscdevice implementation of `/dev/openprom`, supporting SunOS/Solaris and NetBSD-compatible PROM device-tree access and option/property mutation.
- Important symbols: per-file `DATA` with `current_node`/`lastnode`, helpers `copyin/copyout/getstrings`, SunOS handlers (`opromgetprop`, `opromnxtprop`, `opromsetopt`, `opromnext`, etc.), BSD handlers (`opiocget`, `opiocnextprop`, `opiocset`, `opiocgetnext`), and dispatcher `openprom_ioctl()`.
- Dependencies: OF/property APIs, PROM/OpenPROM UAPI structs and ioctl numbers, miscdevice layer, optional PCI-to-OF-node translation under `CONFIG_PCI`.
- Integration role: compatibility bridge from legacy userspace tools to the kernel device tree and options node.
- Risks: property mutation is allowed for writable opens; many operations depend on userspace-supplied buffer sizes and embedded pointers, so copy helpers are central; node lifetime/refcount handling is light and based on stored pointers/phandles; only SunOS-style ioctls are supported in compat mode.
- Study notes: `options_node` is looked up once at init as the `/options` child of the root; SunOS-style `OPROMNEXT` treats phandle 0 specially as “sibling of root”.
