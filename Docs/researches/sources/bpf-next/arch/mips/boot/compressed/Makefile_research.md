# Research: sources/bpf-next/arch/mips/boot/compressed/Makefile

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/Makefile`
Purpose: build the self-decompressing `vmlinuz`/`uzImage` path and its support objects/tools. Important configuration: fixed `BOOT_HEAP_SIZE`, filtered compiler flags, selected decompressor tool per `CONFIG_KERNEL_*`, computed `VMLINUZ_LOAD_ADDRESS` via host tool unless overridden. Integration: packages compressed kernel payload into `piggy.o` and links boot stub `head.o` + decompressor code. Risks/study notes: load-address calculation must avoid overlap with the compressed payload; debug UART choice is platform-config sensitive.
