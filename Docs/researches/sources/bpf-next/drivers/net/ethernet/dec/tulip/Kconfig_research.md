# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/Kconfig

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/Kconfig`
- Purpose: Kconfig menu for the Tulip family and related compatible drivers.
- Important symbols/configuration: top-level `NET_TULIP`; suboptions for `DE2104X`, `TULIP`, `WINBOND_840`, `DM9102`, `ULI526X`, `PCMCIA_XIRCOM`; tuning options like `DE2104X_DSL`, `TULIP_MWI`, `TULIP_MMIO`, `TULIP_NAPI`, `TULIP_NAPI_HW_MITIGATION`; `TULIP_DM910X` forced on for `SPARC`.
- Dependencies/integration: drives which objects from `tulip/Makefile` are built and which code paths are compiled (`CONFIG_TULIP_NAPI`, descriptor skip length, etc.).
- Risks: several options explicitly trade stability vs performance (`TULIP_MMIO`, interrupt mitigation, NAPI); `DE2104X_DSL` changes descriptor layout ABI seen by the device.
- Study notes: this file explains many compile-time conditionals present in `de2104x.c`, `interrupt.c`, and `dmfe.c`.
