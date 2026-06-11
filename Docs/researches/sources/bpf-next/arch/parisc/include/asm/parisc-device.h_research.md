# Research: sources/bpf-next/arch/parisc/include/asm/parisc-device.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/parisc-device.h`
Defines the PA bus `struct parisc_device` / `struct parisc_driver` wrappers around the generic device model, plus helper accessors and the parisc bus type export. Integration is with platform enumeration and driver binding; 64-bit PAT-specific fields are firmware-contract data.
