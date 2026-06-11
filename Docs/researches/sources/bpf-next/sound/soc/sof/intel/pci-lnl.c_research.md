# Research: sources/bpf-next/sound/soc/sof/intel/pci-lnl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-lnl.c`
- Purpose/Integration: PCI binding for Lunar Lake, exposing an IPC4-only, on-demand-boot-capable `sof_dev_desc` and a local `sof_lnl_ops` initialized through `sof_lnl_set_ops()`.
- Key symbols/deps/risks/study notes: `lnl_desc` sets `chip_info = &lnl_chip_info`, `on_demand_dsp_boot = true`, IPC4-only firmware/lib/tplg paths, and nocodec topology; probe/remove go through generic PCI SOF entrypoints. Study note: contrasts with older PCI files by relying on the newer ACE/LNL op-construction path instead of static ops structures.
