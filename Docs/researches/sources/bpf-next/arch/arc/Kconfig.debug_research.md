# Research: sources/bpf-next/arch/arc/Kconfig.debug

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/Kconfig.debug`
Single debug option `16KSTACKS` that doubles kernel stack size from 8K to 16K. It directly affects `THREAD_SIZE_ORDER` in `thread_info.h` and all stack-layout-sensitive assembly. Risk is memory footprint and higher-order allocation pressure.
