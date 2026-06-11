# Research: sources/bpf-next/arch/powerpc/boot/of.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/of.h`
Purpose: declarations and endian helpers for Open Firmware client interface. Key symbols: `of_call_prom()`, `of_claim()`, `of_vmlinux_alloc()`, `of_finddevice/getprop/setprop`, `PROM_ERROR`, `cpu_to_be*`/`be*_to_cpu`. Dependencies: `swab.h` and basic types. Role: common OF ABI contract used by OF console, allocator, and DT access. Risks/study: endian macros are compile-time selected and central to all OF argument marshalling.
