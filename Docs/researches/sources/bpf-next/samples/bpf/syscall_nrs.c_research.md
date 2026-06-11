# Research: sources/bpf-next/samples/bpf/syscall_nrs.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/syscall_nrs.c`
Kbuild helper source that emits syscall number macros through `DEFINE`/`COMMENT` into generated assembly-derived headers, covering `write`, `read`, and one of `mmap2`/`mmap`. It depends on `<linux/kbuild.h>` generation macros and UAPI syscall numbers. Integration role is build-time generation of `syscall_nrs.h`, later used by some BPF samples. Risk is low; its only sensitivity is architecture-specific syscall availability.
