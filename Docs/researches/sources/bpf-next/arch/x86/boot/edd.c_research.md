# Research: sources/bpf-next/arch/x86/boot/edd.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/edd.c`
Queries BIOS Enhanced Disk Drive data and optional MBR signatures for boot disks, storing results into `boot_params.eddbuf` and `boot_params.edd_mbr_sig_buffer`, controlled by `edd=` cmdline options. It depends on BIOS `int 0x13`, boot heap availability, and `linux/edd.h`; key study point is how it carefully bounds heap use while tolerating buggy BIOSes.
