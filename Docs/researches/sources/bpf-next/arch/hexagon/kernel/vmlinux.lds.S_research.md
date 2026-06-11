# Research: sources/bpf-next/arch/hexagon/kernel/vmlinux.lds.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vmlinux.lds.S`
Purpose: Hexagon linker script. Key items: starts linking at `PAGE_OFFSET`, places init text/percpu first, then aligned `.text`, init data, RW/RO data, exception table, BSS, debug sections, module info, ELF details, and `.hexagon.attributes`; uses generated `_PAGE_SIZE` and `_THREAD_SIZE`. Dependencies/integration: coupled with the early boot assumptions in `head.S` and assembly offsets generation. Risks/study: section ordering around `PAGE_OFFSET` is critical because early mappings assume where the kernel lands.
