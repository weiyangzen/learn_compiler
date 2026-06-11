# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie_ipc.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie_ipc.h`
This header defines the Pearl RC/EP handshake bits, interrupt-group masks, DMA address macros, firmware download framing constants, and descriptor flag helpers. It is pure ABI/configuration data shared by host driver and Pearl firmware logic in `pearl_pcie.c`. Risk is very high sensitivity to exact numeric values: any mismatch breaks boot, interrupt routing, or descriptor interpretation.
