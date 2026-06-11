# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp.h`
- Purpose: public NSP management API plus related ETH table and identify/sensor structures.
- Important symbols/configuration: feature-test inline helpers keyed on NSP minor ABI; enums for interfaces, media, autoneg, FEC, version fields, and sensor IDs; `struct nfp_eth_table` and `struct nfp_nsp_identify` define management-plane data layouts surfaced to other driver components.
- Dependencies/integration: consumers include ETH-port management, hwmon helpers, and possibly app-level initialization code.
- Risks/study notes: the inline `has_*` helpers encode ABI expectations in one place; callers should use them before issuing newer NSP commands.
