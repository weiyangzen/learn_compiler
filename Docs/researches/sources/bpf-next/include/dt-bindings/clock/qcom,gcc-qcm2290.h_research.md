# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-qcm2290.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-qcm2290.h`
- GCC binding for QCM2290 with strong camera/media coverage: CAMSS, OPE/TFE/MCLK/CSI timers, QUPV3 wrapper 0, SDCC1/2, USB3 primary, Venus/Vcodec, and associated resets/GDSCs.
- Integration-wise this is the stable lookup table between DT nodes and the GCC driver. Risk centers on similarly named camera clocks (`*_CLK` vs `*_CLK_SRC`) and multiple resource classes in one file; group study around camera, QUPV3, storage, and USB/video domains.
