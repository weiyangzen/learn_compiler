# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.h

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.h`
- Purpose: 82599+ DCB register/bit definitions and prototypes.
- Important symbols/configuration: control bits for `RTTDCS`, `RTRPCS`, `RTTPCS`, UP-to-TC shifts, arbiter credit-field shifts, `IXGBE_RTTPCS_ARBD_DCB`, and `IXGBE_SECTX_DCB`.
- Dependencies: consumed by `ixgbe_dcb_82599.c` and included by other DCB code for prototypes.
- Integration role: per-generation register contract for the newer DCB backend.
- Risks: some names encode policy assumptions, e.g. WSP/SP/DCB arbitration delay constants; readers need the `.c` file context to know when a disable-then-enable sequence is required.
- Study notes: use this as the decode table for `ixgbe_dcb_82599.c` register writes, especially the credit-field shifts and UP-to-TC packing.
