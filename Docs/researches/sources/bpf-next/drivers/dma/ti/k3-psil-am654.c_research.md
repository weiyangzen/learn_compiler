# Research: sources/bpf-next/drivers/dma/ti/k3-psil-am654.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-am654.c`
Static PSI-L map for AM65X (`am654_ep_map`), covering SA2UL, PRU ICSSG Ethernet, several PDMA instances, CPSW0, MCU PDMA, and ADCs. Macros here are slightly simpler than newer SoCs: some endpoint configs omit explicit `mapped_channel_id`/flow metadata and rely on defaults embedded in later consumers. Integration role: baseline SoC map used when `soc_device_match()` identifies family `AM65X`. Study note: because destination entries are sometimes omitted in newer designs via symmetric lookup fallback, compare this file with `k3-psil.c`’s fallback rule when auditing missing TX entries.
