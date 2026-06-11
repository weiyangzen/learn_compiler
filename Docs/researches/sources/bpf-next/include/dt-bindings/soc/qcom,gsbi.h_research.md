# Research: sources/bpf-next/include/dt-bindings/soc/qcom,gsbi.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/qcom,gsbi.h`
Qualcomm GSBI binding definitions for protocol mode selection and CRCI selection. `GSBI_PROT_*` chooses multiplexed serial protocol behavior, while `GSBI_CRCI_*` identifies DMA request lines. Risk is semantic misconfiguration: the same GSBI block can act as I2C/SPI/UART/UIM, so this file encodes hardware mux mode, not just labels.
