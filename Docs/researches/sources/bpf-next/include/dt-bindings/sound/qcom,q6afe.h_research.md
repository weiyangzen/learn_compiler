# Research: sources/bpf-next/include/dt-bindings/sound/qcom,q6afe.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/qcom,q6afe.h`
Backward-compatibility wrapper that includes `qcom,q6dsp-lpass-ports.h` and explicitly warns not to delete it. Its only integration role is preserving old include paths while moving the canonical definitions elsewhere. Study note: compatibility stubs like this are part of source ABI even when functionally empty.
