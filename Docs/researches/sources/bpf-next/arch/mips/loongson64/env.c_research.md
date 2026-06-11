# Research: sources/bpf-next/arch/mips/loongson64/env.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/env.c`
Purpose: main firmware-environment parser for Loongson64, supporting both DTB boot and LEFI firmware tables. It fills global firmware pointers (`eboard`, `einter`, `especial`, `loongson_memmap`), system topology/workaround fields in `loongson_sysconf`, built-in DTB selection, bridge-type detection via host bridge PCI ID, and FDT UART clock fixups through `libfdt`. Integration role is foundational; risks include deep reliance on firmware structure offsets, hardcoded bridge/CPU mappings, and in-place FDT mutation inside a 16 KiB scratch buffer.
