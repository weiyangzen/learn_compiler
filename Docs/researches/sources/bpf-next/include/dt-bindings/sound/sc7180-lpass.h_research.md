# Research: sources/bpf-next/include/dt-bindings/sound/sc7180-lpass.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/sc7180-lpass.h`
Another Qualcomm LPASS compatibility wrapper, this time for SC7180, that only includes `qcom,lpass.h`. Its role is source-level include stability for SoC-specific code. Risk/study note: the closing comment still says `__DT_APQ8016_LPASS_H`, indicating copy-paste drift but no ABI issue.
