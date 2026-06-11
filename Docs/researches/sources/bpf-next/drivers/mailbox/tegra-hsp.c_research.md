# Research: sources/bpf-next/drivers/mailbox/tegra-hsp.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mailbox/tegra-hsp.c`
- Tegra HSP mailbox controller driver for two transport types: doorbells (`mbox_db`) and shared mailboxes (`mbox_sm`). `tegra_hsp_probe()` reads `HSP_INT_DIMENSIONING`, builds channel tables, registers two mailbox controllers, and wires optional doorbell/shared IRQs from DT.
- Key symbols: `struct tegra_hsp_soc` encodes SoC register layout/features; `tegra_hsp_doorbell_*` handles one-bit triggers; `tegra_hsp_sm_*` implements 32-bit and 128-bit shared mailbox payloads; `*_xlate()` translates DT phandles using `dt-bindings/mailbox/tegra186-hsp.h`.
- Risks/study notes: `tegra_hsp_mailbox_flush()` only polls `HSP_SM_SHRD_MBOX`, so 128-bit mailbox flushing may not match the tag-based path; receive helpers pass temporary payload pointers directly into `mbox_chan_received_data()`, so client lifetime assumptions matter; resume replays startup state rather than rebuilding hardware from first principles.
