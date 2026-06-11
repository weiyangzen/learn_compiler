# Research: sources/bpf-next/arch/riscv/boot/loader.lds.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/loader.lds.S`
Purpose: linker script for the minimalist boot loader payload image.

Important symbols/configuration: `OUTPUT_ARCH(riscv)`, `ENTRY(_start)`, location counter `. = KERNEL_LINK_ADDR`, single `.payload` section aligned to 8 bytes.

Dependencies/integration: uses `KERNEL_LINK_ADDR` from included asm headers; places the `loader.S` payload at the kernel link address.

Risks: no extra sections or relocation handling; correctness depends on the payload being usable exactly at `KERNEL_LINK_ADDR`.

Study notes: extremely minimal linker script, useful when tracing `loader.bin` layout.
