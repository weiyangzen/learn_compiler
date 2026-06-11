# Research: sources/bpf-next/sound/soc/sof/intel/pci-mtl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-mtl.c`
- Purpose/Integration: PCI glue for Meteor Lake and Arrow Lake variants, all IPC4-only, using `sof_mtl_set_ops()` to populate a shared ops table.
- Key symbols/deps/risks/study notes: `mtl_desc`, `arl_desc`, and `arl_s_desc` differ in machine arrays, chip descriptors, and firmware/lib filenames; all retain dspless support and common topology path conventions. Risk is platform-description skew, especially because `arl_desc` points to `mtl_chip_info` while `arl_s_desc` uses `arl_s_chip_info`.
