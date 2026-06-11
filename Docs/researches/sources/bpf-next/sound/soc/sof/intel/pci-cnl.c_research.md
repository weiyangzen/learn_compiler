# Research: sources/bpf-next/sound/soc/sof/intel/pci-cnl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-cnl.c`
- Purpose/Integration: Cannon Lake / Coffee Lake / Comet Lake PCI glue, selecting CNL-family machine tables and common HDA probe path.
- Key symbols/deps/risks/study notes: `cnl_desc`, `cfl_desc`, and `cml_desc` differ mostly in ACPI machine arrays and default firmware filenames while sharing `cnl_chip_info` and `sof_cnl_ops_init`; `alt_machines` include SoundWire-specific tables. Study note: this file is mostly platform packaging around the common HDA core.
