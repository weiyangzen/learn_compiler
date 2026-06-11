# Research: sources/bpf-next/arch/powerpc/boot/oflib.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/oflib.c`
Purpose: Open Firmware client-interface implementation and old-OF compatibility helpers. Key symbols: `struct prom_args`, `of_call_prom()`, `of_claim()`, `of_vmlinux_alloc()`, `check_of_version()`, OF DT wrappers. Dependencies: low-level `prom` entry, endian conversions, allocator. Role: marshals service calls, handles special older firmware that requires separate memory/MMU `claim` and `map`, and exposes OF device-tree/property services. Risks/study: hard-coded service names/argument layouts are ABI-critical; `ADDR(x)` truncates to 32-bit, so pointer-size assumptions matter.
