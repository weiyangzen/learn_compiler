# Research: sources/bpf-next/drivers/dma/ti/k3-psil.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil.c`
Implements runtime selection and lookup of K3 PSI-L endpoint maps, exporting `psil_get_ep_config()` and `psil_set_new_ep_config()`. Important symbols are the static `k3_soc_devices[]` family-to-map table, `soc_ep_map` cached under `ep_map_mutex`, and the destination-then-source lookup logic with symmetric fallback by clearing `K3_PSIL_DST_THREAD_ID_OFFSET`. It depends on `sys_soc` family matching, device tree parsing of `dmas`/`dma-names`, and the map declarations from `k3-psil-priv.h`. Integration role: serves as the central resolver used by K3 DMA/UDMA clients to convert thread IDs into endpoint configuration, and optionally lets a driver overwrite a resolved endpoint config in place. Risks/study points: `psil_set_new_ep_config()` mutates the shared static map entry, so changes are global for the running system; this is powerful but means callers must avoid unintended cross-device side effects.
