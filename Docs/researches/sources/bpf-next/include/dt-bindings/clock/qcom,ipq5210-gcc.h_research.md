# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq5210-gcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5210-gcc.h`
- IPQ5210 GCC clock binding focused on networking/router hardware: NSS, PCIe0/1, USB0, QUPV3, SDCC1, UNIPHY blocks, LPASS, QDSS, QPIC, and shared GPLL roots.
- This excerpt exposes clocks only, so resets/GDSCs are not part of this ABI surface here. Risks are typical IPQ ones: many bus clocks differ only by `M/S/AHB/AUX/PIPE/RCHNG` suffixes.
