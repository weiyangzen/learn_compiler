# Research: sources/bpf-next/arch/x86/boot/memory.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/memory.c`
Performs BIOS memory detection via `E820`, `E801`, and `0x88`, filling `boot_params.e820_table`, `alt_mem_k`, and `screen_info.ext_mem_k`. The code is defensive about BIOS oddities, especially in `detect_memory_e820()`, where a temporary buffer is used because some BIOSes mutate only parts of the returned structure.
