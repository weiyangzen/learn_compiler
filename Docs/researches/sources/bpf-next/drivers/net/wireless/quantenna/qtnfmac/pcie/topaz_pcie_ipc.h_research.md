# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie_ipc.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie_ipc.h`
This header defines Topaz boot states, BDA flags, descriptor encoding, endianness-detect magic values, host-address helpers, and firmware block-upload macros. It is the protocol/ABI spine for `topaz_pcie.c`, especially during pre-init, firmware upload, and queue operation. The main risk is again ABI drift: these constants directly encode endpoint expectations.
