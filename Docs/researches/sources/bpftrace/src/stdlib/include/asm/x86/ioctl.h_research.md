# Research: sources/bpftrace/src/stdlib/include/asm/x86/ioctl.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/x86/ioctl.h`
Purpose: x86 ioctl number construction/decoding header. Important symbols: `_IOC` layout macros, request constructors, and extraction helpers. Integration role: shared ABI mechanism for command numbering across x86 userspace and drivers. Risks/study notes: coupling to `sizeof(argtype)` means ABI depends on compilation model; this matters especially across x86 ILP32 vs LP64 variants.
