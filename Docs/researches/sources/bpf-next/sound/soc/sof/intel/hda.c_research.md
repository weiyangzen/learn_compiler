# Research: sources/bpf-next/sound/soc/sof/intel/hda.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda.c`
- Purpose/Integration: Main Intel HDA SOF platform glue: BAR mapping, bus/controller init, capability scan, IRQ top-half/thread, SoundWire probe/startup/teardown, machine-driver selection, NHLT-driven topology fixups, probe/remove lifecycle, and client registration.
- Key symbols/deps/risks/study notes: major entry points are `hda_dsp_probe_early()`, `hda_dsp_probe()`, `hda_dsp_remove()`, `hda_machine_select()`, and `hda_pci_intel_probe()`; SoundWire handling splits legacy/common vs ACE2+ extended-link cases and reuses multi-link helpers; topology naming is dynamically patched from DMIC count, SSP mask, BT mask, amp/codec type, and module overrides. Risks: probe/remove is deeply stateful with many partial-unwind branches, behavior changes heavily with Kconfig and `dspless_mode_selected`, dynamic topology filename mutation is easy to break when adding quirks, and generic machine selection deliberately disables SoundWire startup when external HDA codecs are present.
