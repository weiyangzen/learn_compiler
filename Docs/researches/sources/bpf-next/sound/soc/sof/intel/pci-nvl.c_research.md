# Research: sources/bpf-next/sound/soc/sof/intel/pci-nvl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-nvl.c`
- Purpose/Integration: PCI glue for Nova Lake variants, IPC4-only and on-demand-boot capable, using `sof_nvl_set_ops()` and `nvl_*_chip_info`.
- Key symbols/deps/risks/study notes: `nvl_desc` and `nvl_s_desc` primarily differ in chip descriptor and firmware/lib filenames; both reuse generic `hda_pci_intel_probe()` and `sof_pci_remove/shutdown`. Low algorithmic risk; errors here mostly manifest as wrong platform assets or wrong chip descriptor selection.
