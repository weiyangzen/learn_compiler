# Research: sources/bpf-next/arch/s390/include/asm/physmem_info.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/physmem_info.h`
Early physical-memory discovery metadata. `struct physmem_info` stores detected online ranges, reserved ranges by type, usable limits, and source provenance; iterators walk usable, all-online, per-type reserved, or all reserved ranges, and helper functions expose source/type names. Integration is with boot memory detection, reserved-region accounting, and address translation via `__va` for chained reserved blocks; risk is early-boot lifetime of chained reserved blocks and 64-bit-to-`unsigned long` truncation assumptions on this architecture.
