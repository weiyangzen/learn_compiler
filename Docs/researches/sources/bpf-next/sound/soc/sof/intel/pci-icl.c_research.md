# Research: sources/bpf-next/sound/soc/sof/intel/pci-icl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-icl.c`
- Purpose/Integration: PCI glue for Ice Lake and Jasper Lake/N platforms, wiring PCI IDs to `icl_chip_info` or `jsl_chip_info` with appropriate machine tables and firmware paths.
- Key symbols/deps/risks/study notes: `icl_desc` uses `sof_icl_ops`; `jsl_desc` reuses `sof_cnl_ops`; both allow IPC3 and IPC4 and dspless mode. Risk is descriptor mismatch across near-family SKUs because the runtime behavior is chosen here before any HDA bring-up begins.
