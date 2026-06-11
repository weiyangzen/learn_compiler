# Research: sources/bpf-next/arch/mips/lantiq/falcon/prom.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/falcon/prom.c`
Purpose: Falcon SoC identification and exception-vector setup.

Important symbols/configuration: `ltq_soc_detect()` reads `FALCON_CHIPID`, `FALCON_CHIPCONF`, `FALCON_CHIPTYPE`, fills `struct ltq_soc_info`, and sets `board_nmi_handler_setup` / `board_ejtag_handler_setup`; revision string is synthesized from `rev` and `srev`.

Dependencies/integration: depends on Falcon MMIO register defines from SoC headers and common Lantiq PROM types. It is called from common `prom_init()`.

Risks: unknown `partnum` is treated as unreachable; vector setup writes raw function pointers into boot registers, so address layout assumptions matter.

Study notes: part/type decoding distinguishes Falcon-D/V/M subvariants under a common compatible string.
