# Research: sources/bpf-next/drivers/net/ethernet/spacemit/Kconfig

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/spacemit/Kconfig`
Purpose: vendor menu and driver enablement for SpacemiT Ethernet support. Important configuration: `NET_VENDOR_SPACEMIT` gates the subtree; `SPACEMIT_K1_EMAC` is a tristate, depends on `ARCH_SPACEMIT || COMPILE_TEST`, `MFD_SYSCON`, and `OF`, and selects `PHYLIB`. Integration role: this is the Kconfig entry point that exposes `k1_emac` as module/built-in support for the K1 SoC MAC. Study notes/risk: minimal policy here; buildability depends on DT/syscon availability and PHYLIB being selected by the driver option.
