# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/regs.h

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/regs.h`
Purpose: VF-visible register offsets and a small set of VFMRQC/flush constants.

Important symbols/configuration: queue register blocks (`VFRDBAL/H`, `VFRDLEN`, `VFRXDCTL`, `VFTDBAL/H`, `VFTDLEN`, `VFTXDCTL`), interrupt registers (`VTEICR/S/M/C`, `VTEITR`, `VTIVAR`), stats registers, RSS registers (`VFRSSRK`, `VFRETA`, `VFMRQC`), and `IXGBE_WRITE_FLUSH`.

Dependencies: consumed by `vf.c`, `mbx.c`, and `ixgbevf_main.c`.

Integration role: hardware register ABI layer for the VF side. All descriptor-ring setup, interrupt moderation, link/stat reads, and RSS programming depend on these offsets.

Risks: pure register-definition header, so correctness is entirely ABI-sensitive. A wrong offset or bit constant would corrupt queue programming or stats.

Study notes: pair this header with queue configuration functions in `ixgbevf_main.c` to understand the hardware programming sequence.
