# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_regs.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_regs.h`
- Purpose: canonical SB1250/112x absolute addresses and relative offsets for memory controller, L2, PCI/LDT, MAC/DMA, DUART, serial, generic bus, GPIO, SMBus, timers, IMR, trace, generic DMA, and the physical map.
- Important symbols: `A_*_BASE`, `R_*` offset families, address-builder macros like `A_MAC_REGISTER`, `A_MAC_DMA_REGISTER`, `A_DUART_CHANREG`, `A_IMR_REGISTER`, `A_MAILBOX_REGISTER`, and `A_SCD_PERF_CNT(n)`.
- Dependencies: only `sb1250_defs.h`; many entire blocks are wrapped in `SIBYTE_HDR_FEATURE_1250_112x` or later-pass guards.
- Integration role: this is the address backbone for nearly all other SiByte headers and low-level drivers.
- Risks/study notes: the file mixes absolute addresses with relative offsets by design, so misuse of `A_*` versus `R_*` is easy; it also contains an explicit warning that `MAC_NUM_PORTS` is not universally correct and depends on SoC type.
