# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-camcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-camcc.h`
- Kaanapali CAM_CC binding with a very full camera fabric: CCI0-2, CSI0-5 timers, CSID/CSIPHY, ICP0/1, IFE-lite, IPE, OFE, TFE0-2, JPEG, multiple PLLs, GDSCs, and resets.
- The integration role is strong because many DT camera subnodes will reference this provider directly. Study by functional stage and keep fast/slow AHB, RT/NRT, and per-engine clock families separate to avoid symbol confusion.
