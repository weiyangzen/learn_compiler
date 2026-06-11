# Research: sources/bpf-next/include/dt-bindings/sound/apq8016-lpass.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/apq8016-lpass.h`
Compatibility wrapper for APQ8016 LPASS bindings that simply includes `qcom,lpass.h`. Its purpose is source compatibility while centralizing AIF IDs in the common Qualcomm header. Study note: there is no local namespace here, so changes belong in the shared include.
