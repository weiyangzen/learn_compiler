# Research: sources/bpf-next/drivers/nfc/Kconfig

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/Kconfig`
- Purpose: top-level Kconfig menu for NFC device drivers under `drivers/nfc`.
- Important symbols/config: directly defines `NFC_TRF7970A`, `NFC_MEI_PHY`, `NFC_SIM`, `NFC_PORT100`, and `NFC_VIRTUAL_NCI`, then includes vendor subtrees with `source` statements (`fdp`, `pn544`, `pn533`, `microread`, `nfcmrvl`, etc.).
- Integration/risk/study notes: this is the build-time entry point for the NFC driver set in this subset. Dependencies show expected subsystem layering: NCI/HCI/digital stacks, bus requirements, and optional MEI support. Module names are declared in help text and mirrored later in `Makefile`.
