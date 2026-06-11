# Research: sources/bpf-next/include/dt-bindings/sound/qcom,wcd934x.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/qcom,wcd934x.h`
WCD934x audio interface IDs, extending the WCD9335-style set with `AIF4_VIFEED` and `AIF4_MAD_TX`. Integration role is the same: DT/driver interface selection for codec data paths. Risk is mild compatibility confusion because the macro names overlap conceptually but not completely with WCD9335.
