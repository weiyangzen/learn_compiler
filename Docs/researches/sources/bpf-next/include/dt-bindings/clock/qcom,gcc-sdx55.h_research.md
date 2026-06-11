# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdx55.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdx55.h`
- SDX55 modem/platform GCC binding with BLSP1 serial blocks, CE1 crypto, EMAC, PCIe, SDCC1, USB3, and power/reset indices.
- The numbering starts at `3`, implying reserved or externally defined earlier IDs; consumers must not assume zero-based density. This file is smaller, but the ABI risk is still real because modem trees often reference only a subset and silent reuse of IDs would be hard to notice.
