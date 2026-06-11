# Research: sources/bpftrace/src/stdlib/include/asm/riscv/ioctl.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/ioctl.h`
Purpose: generic ioctl request encoding/decoding interface used on RISC-V. Important symbols: `_IOC_*` bit sizes/masks/shifts, `_IO/_IOR/_IOW/_IOWR`, decode helpers, `IOC_IN/OUT/INOUT`. Integration role: central ABI helper for constructing stable ioctl numbers and decoding them in userspace or tooling. Risks/study notes: request numbers embed `sizeof(argtype)`, so type-layout drift changes ABI; the 14-bit size field caps payload encoding at 16 KiB - 1.
