# Research: sources/bpf-next/drivers/net/fddi/skfp/h/supern_2.h

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/supern_2.h`
Purpose: master hardware definition header for the AMD Supernet II/III FDDI chipset, covering FORMAC(+), PLC, optional Motorola ELM/Quad-ELM, descriptor formats, register maps, bitfields, timing constants, and board-side request encodings.

- Important symbols: `union rx_descr`, `union tx_descr`, `union tx_pointer`, `struct tx_queue`; descriptor status masks like `RD_S_*`, `TD_C_*`, `RX_*`; FORMAC register addresses `FM_*`; PLC register addresses `PL_*`; command opcodes `FM_I*`; timing/BIST constants `TP_*`, `PLC_*_BIST`.
- Configuration gates: `PCI` implies `SUPERNET_3`; layout and available registers change under `SUPERNET_3`, `MOT_ELM`, `LITTLE_ENDIAN`, `TAG_MODE`-adjacent usage. Several comments explicitly note Supernet II vs III semantic differences.
- Dependencies: relies on kernel/basic integer typedefs supplied elsewhere (`u_long`, `u_short`, `u_char`), and on code that maps these symbolic offsets onto actual MMIO/PIO accesses.
- Integration role: this is the ABI contract between driver logic and hardware. All transmit/receive ring setup, interrupt decoding, PLC/PCM control, and MAC configuration in later C files use these constants directly.
- Risks: many bitfields are endianness-sensitive; some symbols alias to different meanings on Supernet III; comments note documentation inconsistencies (`ST2L` bit order) and hidden registers. Any mismatch between bitfield layout and raw mask usage would be catastrophic.
- Study notes: track three clusters separately: descriptor words, FORMAC registers, PLC registers. The receive/transmit descriptor masks here are directly consumed in `hwmtm.c`; PLC bits are central in `pcmplc.c`.
