# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_x550.h

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_x550.h`
- Purpose: public declarations for X550-specific helpers exported from `ixgbe_x550.c`.
- Important symbols/configuration: exposes `ixgbe_mvals_x550em_a`, `ixgbe_set_fw_drv_ver_x550`, source-address pruning, ethertype anti-spoofing, and MDD control/recovery functions.
- Dependencies: includes `ixgbe_type.h` for `struct ixgbe_hw`, integer types, and `IXGBE_MVALS_IDX_LIMIT`.
- Integration role: lets the rest of the ixgbe driver reference X550-only ops without pulling in the large implementation file.
- Risks: minimal by itself; correctness depends on prototypes matching the implementation and on callers using X550-only helpers on appropriate hardware.
- Study notes: treat it as the narrow ABI surface for the X550 implementation file.
