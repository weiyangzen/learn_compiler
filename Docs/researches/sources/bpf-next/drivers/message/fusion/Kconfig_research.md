# Research: sources/bpf-next/drivers/message/fusion/Kconfig

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/message/fusion/Kconfig`
- Purpose: Kconfig surface for Fusion MPT drivers.
- Key symbols/deps/integration: transport drivers `FUSION_SPI`, `FUSION_FC`, `FUSION_SAS`; support modules `FUSION_CTL`, `FUSION_LAN`; tuning/debug switches `FUSION_MAX_SGE` and `FUSION_LOGGING`; dependencies tie these to PCI, SCSI, FC/SAS attrs, and NET_FC.
- Risks/study notes: `FUSION_MAX_SGE` is the main behavior/perf knob exposed here; the file is configuration-only but tells you which functional slices exist and which objects should appear in the Fusion build.
