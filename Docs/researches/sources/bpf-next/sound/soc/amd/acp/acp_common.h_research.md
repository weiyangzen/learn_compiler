# Research: sources/bpf-next/sound/soc/amd/acp/acp_common.h

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp_common.h`
- Purpose: tiny revision-ID header shared across the ACP stack.
- Important symbols: PCI revision constants for Renoir, VanGogh, Rembrandt, ACP63, ACP70, ACP71, ACP72.
- Dependencies/integration: included by `amd.h` and `acp-mach.h`.
- Risks: none visible; correctness is entirely in the constant values.
- Study notes: `ACP_RMB_PCI_ID` is uppercase `0x6F`, matching the lowercase `0x6f` case in `acp-pci.c`.
