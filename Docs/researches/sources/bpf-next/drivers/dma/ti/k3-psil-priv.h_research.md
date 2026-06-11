# Research: sources/bpf-next/drivers/dma/ti/k3-psil-priv.h

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-priv.h`
Private header defining the internal PSI-L map model: `struct psil_ep`, `struct psil_ep_map`, the `psil_get_ep_config()` prototype, and extern declarations for all SoC maps. Important contract: `psil_ep_map` contains separate source/destination arrays, and the comment documents the symmetric fallback rule for missing destination entries by masking `K3_PSIL_DST_THREAD_ID_OFFSET`. Integration role: shared ABI within the TI PSI-L library objects, linking declarative SoC tables with the lookup implementation. Study note: this header is the minimal schema to understand every `k3-psil-*.c` file.
