# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-mci.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-mci.h`
- Purpose: public MCI protocol/register definitions and struct layout.
- Important symbols: MCI control/result register offsets and flags, SX8 TS config bits, command IDs (`MCI_CMD_SEARCH_DVBS`, `SX8_CMD_START_IQ`, etc.), result status constants, and the protocol structs `mci_command`, `mci_result`, `mci_base`, `mci`, `mci_cfg`.
- Integration: forms the ABI between generic MCI transport and board-specific implementations like SX8.
- Risks/study notes: union-heavy packed command/result structs rely on exact field layout; this is effectively a firmware command ABI, so changes must stay wire-compatible.
