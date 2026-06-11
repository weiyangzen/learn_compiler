# Research: sources/bpf-next/arch/s390/include/uapi/asm/dasd.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/dasd.h`
Large DASD userspace ABI: device information structs, profiling/statistics, formatting/checking parameters, cache attribute control, EMC Symmetrix hooks, SNID data, and many ioctls. It is an especially compatibility-sensitive header because it mixes legacy and newer structs (`dasd_information_t` vs `dasd_information2_t`) and exposes many packed hardware-derived fields.
