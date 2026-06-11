# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc7180.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc7180.h`
- SC7180 GCC binding for QUPV3 wrap0/1, QSPI, SDCC1/2, UFS PHY, USB3 primary, NPU, video, PDM, and a small reset/GDSC set. It provides the DT-facing IDs the GCC driver resolves.
- The file is cleaner than older parts but still mixes source clocks, leaf clocks, resets, and power domains. Study notes: separate the always-on PLL/root entries from the bus/peripheral branches, and watch the UFS/USB auxiliary versus core clock families.
