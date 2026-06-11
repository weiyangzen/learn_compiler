# Research: sources/bpf-next/drivers/net/fddi/skfp/h/skfbi.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/skfbi.h`
- Purpose/integration: hardware register map and bit definitions for SysKonnect FBI/FDDI PCI adapters, including control/status registers, timers, LEDs, BMUs, PCI config access, and convenience macros for address/register access.
- Important symbols/deps: register families `B0_*`..`B5_*`, interrupt bits `IS_*`/`IRQ_*`, BMU bits `CSR_*`, memory-register helpers `MARW/MARR/MDRW`, address macros `ADDR`, `FM_A`, `PCI_C`, and `PLC(np, reg)`.
- Risks/study notes: this header is the hardware ABI for nearly every low-level C file; addressing changes under `MEM_MAPPED_IO`, and some macros have side effects (`ADDR` writes RAP bank select); many comments distinguish Da Vinci vs Monalisa hardware variants.
