# Research: sources/bpf-next/arch/mips/include/asm/jazz.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/jazz.h`
Legacy Jazz/PICA platform MMIO map header for MIPS. It defines fixed virtual register addresses, IRQ/DMA numbers, device base addresses, LED segment encodings, keyboard register layouts, DRAM config bitfields, and inline MMIO helpers such as `pica_set_led()` and `r4030_{read,write}_reg{16,32}()`. Dependencies are mostly generic MIPS IRQ/CPU constants plus inline asm barriers; integration-wise this is the contract used by board, timer, DMA, keyboard, and bus-support code. Risks/study notes: addresses are explicitly virtual/TLB-wired rather than raw physical, `dram_configuration` is endianness-sensitive, and the `keyboard_hardware` alias is marked as temporary and not RC3xxx-ready.
