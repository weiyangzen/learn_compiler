# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/Makefile

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/Makefile`
- Purpose: build glue for the Fungible Ethernet driver.
- Important symbols/config: `ccflags-y` exposes `funcore` headers; `funeth.o` links `funeth_main.o`, RX/TX, devlink, and ethtool modules; `funeth_ktls.o` is conditional on `CONFIG_TLS_DEVICE`.
- Dependencies/integration: shows the driver is layered on the shared core and optionally extends into kTLS offload.
- Risks/study notes: useful for mapping feature files even though only `funeth_devlink.c` is present in this work item.
