# Research: sources/bpf-next/include/uapi/linux/if_macsec.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_macsec.h`
- Purpose: generic netlink UAPI for configuring and dumping MACsec state.
- Important symbols: family identity `MACSEC_GENL_NAME`, `MACSEC_GENL_VERSION`; cipher IDs; key length constants; nested attr enums `macsec_attrs`, `macsec_secy_attrs`, `macsec_rxsc_attrs`, `macsec_sa_attrs`, `macsec_offload_attrs`; command enum `macsec_nl_commands`; stats attr enums.
- Dependencies/integration: uses `linux/types.h`; complements `if_link.h` MACSEC link attrs by defining the control-plane API for SecY/RXSC/SA objects and offload state.
- Risks: mixed-width counters (`u32` per-SA stats vs `u64` per-SecY/RXSC/TXSC stats), XPN-only fields (`SSCI`, `SALT`, 64-bit PN) require mode-aware parsing. Generic netlink attr nesting must match enum namespaces exactly.
- Study notes: think in MACsec object graph terms: SecY -> TXSA/RXSC -> RXSA, plus stats and offload.
