# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.h

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.h`
- Purpose: 82598-specific DCB register bit definitions and function prototypes.
- Important symbols/configuration: arbiter control masks like `IXGBE_DPMCS_*`, `IXGBE_RT2CR_*`, `IXGBE_TDTQ2TCCR_*`, `IXGBE_TDPT2TCCR_*`, `IXGBE_PDPMCS_*`, packet-buffer size constants, and the 82598 DCB programming prototypes.
- Dependencies: used exclusively by 82598 DCB implementation and callers dispatching into it.
- Integration role: isolates older-generation register layout/bit encodings from the generic DCB layer.
- Risks: bitfield constants are hardware-specific and terse; using them against another MAC family would misprogram arbitration. The packet-buffer constants are definitions only here; actual sizing policy is elsewhere.
- Study notes: treat this as a register glossary for `ixgbe_dcb_82598.c`; most names mirror the registers touched there.
