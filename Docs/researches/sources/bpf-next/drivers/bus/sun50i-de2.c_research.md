# Research: sources/bpf-next/drivers/bus/sun50i-de2.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/sun50i-de2.c`
- Purpose: minimal Allwinner A64 DE2 bus wrapper. It claims SRAM for the display engine and populates child devices.
- Important symbols: `sun50i_de2_bus_probe()`, `sun50i_de2_bus_remove()`, and the single compatible `"allwinner,sun50i-a64-de2"`.
- Dependencies/integration: depends on `sunxi_sram_claim()/release()` and OF child population; built in rather than loadable via `builtin_platform_driver`.
- Risks/study notes: no child depopulation on remove; otherwise intentionally thin and acts mainly as a resource-enablement shim.
