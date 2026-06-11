# Research: sources/bpf-next/sound/soc/sof/intel/pci-skl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-skl.c`
- Purpose/Integration: PCI binding for Skylake/Kabylake-class HDA SOF devices, notably IPC4-only in this visible code and still dspless-capable.
- Key symbols/deps/risks/study notes: `skl_desc` and `kbl_desc` differ in machine tables and default firmware path/filename; both use `sof_skl_ops_init` and `hda_ops_free`. Risk is mostly legacy-platform compatibility because older families often carry the most quirks while this file itself is thin configuration glue.
