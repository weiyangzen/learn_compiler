# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/fw.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/fw.h`
- Purpose: firmware-facing packed structures and limits for WILC configuration payloads.
- Important symbols: PMKID structures, key payload formats (`wilc_sta_wpa_ptk`, `wilc_ap_wpa_ptk`, `wilc_wpa_igtk`, `wilc_gtk_key`), `struct wilc_join_bss_param`, and `struct wilc_external_auth_param`.
- Integration role: HIF code serializes these packed layouts into WID messages sent to firmware.
- Risks: structure packing and flexible-array layout are ABI-critical; any field reordering or alignment change breaks firmware communication. `get_bank_offset_from_bank_index()` encodes NVMEM bank register mapping logic.
