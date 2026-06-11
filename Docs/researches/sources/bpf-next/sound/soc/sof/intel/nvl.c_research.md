# Research: sources/bpf-next/sound/soc/sof/intel/nvl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/nvl.c`
- Purpose/Integration: Nova Lake specialization that largely reuses Panther Lake ops while selecting Lunar Lake-style extended SoundWire handling and ACE4 descriptors.
- Key symbols/deps/risks/study notes: `sof_nvl_set_ops()` delegates entirely to `sof_ptl_set_ops()`; `nvl_chip_info` and `nvl_s_chip_info` mostly mirror PTL/LNL/MTL building blocks but set `hw_ip_version = SOF_INTEL_ACE_4_0` and use `lnl_*` IRQ helpers. Risks: almost all behavior is inherited, so correctness depends on cross-generation compatibility of reused PTL ops and LNL SoundWire interrupt logic.
