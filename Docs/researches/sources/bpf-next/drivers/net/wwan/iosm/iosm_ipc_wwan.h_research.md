# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_wwan.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_wwan.h`
- Purpose: declares WWAN init/deinit/RX/flow-control entry points for the IOSM WWAN layer.
- Important symbols: `ipc_wwan_init()`, `ipc_wwan_deinit()`, `ipc_wwan_receive()`, `ipc_wwan_tx_flowctrl()`.
- Dependencies/integration: thin public surface over the implementation in `iosm_ipc_wwan.c`.
- Risks/study notes: `ipc_wwan_receive()` documents DSS vs IP interface IDs, but that distinction is not consumed in the visible implementation.
