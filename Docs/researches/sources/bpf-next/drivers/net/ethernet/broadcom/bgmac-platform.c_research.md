# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-platform.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-platform.c`
- Platform-device binding for the same generic BGMAC core, used on AMAC/NSP/NS2 style DT-described SoCs instead of BCMA.
- Important symbols are the MMIO/IDM access wrappers, clock enable logic via `BCMA_IOCTL`-style registers, optional NICPM speed programming (`bgmac_nicpm_speed_set`), `platform_phy_connect`, and `bgmac_probe/remove` with optional `idm_base` and `nicpm_base` resources.
- Depends on devicetree resources, phylib, `bgmac.c`, and the register/feature definitions from `bgmac.h`. It integrates by populating the `struct bgmac` ops table and then calling `bgmac_enet_probe`.
- Risks/study notes: several callbacks are intentionally `WARN_ON` stubs because those paths should not occur on this transport; `idm_base` and `nicpm_base` are optional and materially change behavior; if no `phy-handle` exists the code forces a fixed-link direct-connect model plus `FORCE_SPEED_2500`.
