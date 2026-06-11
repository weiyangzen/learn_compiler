# Research: sources/bpf-next/drivers/mtd/hyperbus/Kconfig

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/hyperbus/Kconfig`
- Purpose: Build configuration for HyperBus support and specific HyperBus controller drivers.
- Important symbols/configuration: `MTD_HYPERBUS` selects CFI/mapping prerequisites; `HBMC_AM654` enables TI AM65x controller support and implies mux support; `RPCIF_HYPERBUS` enables Renesas RPC-IF HyperBus support and depends on `MTD_CFI_BE_BYTE_SWAP`.
- Dependencies: `HAS_IOMEM`, controller-specific platform dependencies (`ARCH_K3`, `RENESAS_RPCIF`), and several MTD CFI helpers.
- Integration role: Ensures HyperBus controllers build only when the generic HyperBus/CFI substrate is present.
- Risks/study notes: controller entries rely on different lower-level subsystems and byte-order assumptions; `RPCIF_HYPERBUS`’s explicit big-endian byte swap dependency is significant for ABI expectations.
