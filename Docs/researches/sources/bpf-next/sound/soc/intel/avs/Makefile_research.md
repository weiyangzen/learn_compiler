# Research: sources/bpf-next/sound/soc/intel/avs/Makefile

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/avs/Makefile`
- Purpose: Build wiring for the newer Intel AVS driver stack.
- Important symbols/config: Core object list `snd-soc-avs-y := dsp.o ipc.o messages.o utils.o core.o loader.o topology.o path.o pcm.o board_selection.o control.o sysfs.o`, plus platform files (`skl.o`, `apl.o`, `cnl.o`, `icl.o`, `tgl.o`, `mtl.o`, `lnl.o`, `ptl.o`), optional debugfs/probes, and `boards/`.
- Dependencies: Guarded by `CONFIG_SND_SOC_INTEL_AVS`; extra debug objects require `CONFIG_DEBUG_FS`.
- Integration role: Shows AVS is a separate, more modern driver family living alongside legacy SST, not part of the same object graph.
- Risks: None in source terms, but this split matters when comparing legacy Atom SST with AVS paths.
- Study notes: Useful contrast point: AVS is organized around common core + per-platform DSP ops, similar in concept but broader and newer than the SST stack.
