# Research: sources/bpf-next/sound/soc/qcom/qdsp6/Makefile

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/Makefile`
- Purpose: Kbuild recipe for the Qualcomm QDSP6 audio subsystem objects in this directory.
- Important symbols/configuration: composite objects `snd-q6dsp-common-y` and `snd-q6apm-y`; feature-gated objects added by `CONFIG_SND_SOC_QDSP6_*`.
- Dependencies: Kconfig selects which DSP service drivers build, including AFE, ADM, ASM, APM, PRM, USB, and LPASS clock/DAI pieces.
- Integration role: defines link composition boundaries, notably that `audioreach.o` is part of `snd-q6apm.o` and that `q6afe-dai.o` / `q6afe-clocks.o` are standalone modules under their respective configs.
- Risks/study notes: build behavior is entirely config-driven; if tracing symbol provenance, note whether code lands in a composite object or its own module.
