# Research: sources/bpf-next/arch/arm/probes/Makefile

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/probes/Makefile`
Purpose: Kbuild rules for ARM probe decoding support used by kprobes and uprobes.

Important symbols/configuration: always builds `decode.o`; `decode-arm.o` is used for uprobes and for kprobes when not building a Thumb-2 kernel; `decode-thumb.o` is added only under `CONFIG_THUMB2_KERNEL`; subdirectories `uprobes/` and `kprobes/` are config-gated.

Dependencies: `CONFIG_UPROBES`, `CONFIG_KPROBES`, `CONFIG_THUMB2_KERNEL`.

Integration role: selects the decode backends needed for the kernel’s instruction set and probe features.

Risks: ARM-vs-Thumb decoder inclusion is compile-time, so unsupported combinations rely on config correctness rather than runtime dispatch.

Study notes: this file is the quickest way to see that `decode-arm.c` and `decode-thumb.c` are shared decode libraries, not standalone probe handlers.
