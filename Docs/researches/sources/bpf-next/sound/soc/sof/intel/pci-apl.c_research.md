# Research: sources/bpf-next/sound/soc/sof/intel/pci-apl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-apl.c`
- Purpose/Integration: PCI binding table for Apollo Lake / Gemini Lake HDA SOF devices, mapping PCI IDs to `sof_dev_desc` instances and the generic `hda_pci_intel_probe()` entry.
- Key symbols/deps/risks/study notes: `bxt_desc` and `glk_desc` define supported IPC versions, firmware/library/topology paths, nocodec topology names, and op-init hooks (`sof_apl_ops_init`, `hda_ops_free`). Risks are mostly configuration drift: wrong filenames, machine tables, or chip descriptors break platform selection rather than runtime HDA logic.
