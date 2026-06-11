# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_devids.h

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_devids.h`
- Purpose: PCI device ID constants for IDPF-supported PF and VF functions.
- Important symbols: `IDPF_DEV_ID_PF` (`0x1452`) and `IDPF_DEV_ID_VF` (`0x145C`).
- Dependencies: none beyond normal inclusion.
- Integration role: used by PCI ID tables or mode-selection logic elsewhere in the driver.
- Risks: minimal; correctness matters because probe binding depends on these constants.
- Study notes: tiny file, but it confirms the driver serves both PF and VF device IDs under the IDPF family.
