# Research: sources/bpf-next/drivers/net/ethernet/toshiba/Makefile

Source group: `group-002670-2f57ea5d4b16`
Grouped report: `Docs/researches/groups/group-002670-2f57ea5d4b16_research.md`

## `sources/bpf-next/drivers/net/ethernet/toshiba/Makefile`
- Purpose: build rules for Toshiba Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_GELIC_NET) += ps3_gelic.o`; `gelic_wireless-$(CONFIG_GELIC_WIRELESS) += ps3_gelic_wireless.o`; `ps3_gelic-objs += ps3_gelic_net.o $(gelic_wireless-y)`; `obj-$(CONFIG_TC35815) += tc35815.o`.
- Dependencies: driven directly by the Kconfig symbols above.
- Integration role: builds `ps3_gelic.o` as a composite object with optional wireless support compiled in, and builds `tc35815.o` independently.
- Risks: no major logic risk, but wireless support is link-time composition inside `ps3_gelic.o`, so studying runtime behavior requires remembering it is not a separate module boundary.
- Study notes: this Makefile is a compact map from config symbols to object topology; it is useful mainly for understanding that GELIC wireless code is conditionally folded into the main PS3 driver.
