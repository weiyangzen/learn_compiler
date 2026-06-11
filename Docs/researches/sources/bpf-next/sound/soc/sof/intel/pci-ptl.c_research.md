# Research: sources/bpf-next/sound/soc/sof/intel/pci-ptl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-ptl.c`
- Purpose/Integration: Panther Lake / Wildcat Lake PCI binding layer for IPC4-only HDA SOF devices using PTL-family ops.
- Key symbols/deps/risks/study notes: `ptl_desc` and `wcl_desc` define platform-specific firmware/lib filenames while sharing ACPI machine tables, on-demand boot, and `sof_ptl_ops_init()`. Study note: structurally identical to newer PCI descriptors, reflecting that most complexity has moved into shared platform ops.
