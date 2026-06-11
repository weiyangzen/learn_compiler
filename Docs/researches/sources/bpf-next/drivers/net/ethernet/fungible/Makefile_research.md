# Research: sources/bpf-next/drivers/net/ethernet/fungible/Makefile

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/Makefile`
- Purpose: build glue for the Fungible subtree.
- Important symbols/config: `CONFIG_FUN_CORE` builds `funcore/`; `CONFIG_FUN_ETH` builds `funeth/`.
- Dependencies/integration: maps Kconfig selections into object directories.
- Risks/study notes: straightforward; useful mainly when tracing which objects appear under different configs.
