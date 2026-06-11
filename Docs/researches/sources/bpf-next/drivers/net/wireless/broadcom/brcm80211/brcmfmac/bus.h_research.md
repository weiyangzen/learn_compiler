# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bus.h

Source group: `group-002783-c62ee2277c22`
Grouped report: `Docs/researches/groups/group-002783-c62ee2277c22_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bus.h`
- Purpose: defines the bus-layer contract between `brcmfmac` common logic and transport-specific backends (`sdio`, `usb`, `pcie`), including transport state, msgbuf ring layout, firmware-vendor tagging, and bus lifecycle hooks.
- Important symbols: `enum brcmf_fwvendor`, `enum brcmf_bus_state`, `enum brcmf_bus_protocol_type`, `enum brcmf_blob_type`; `struct brcmf_bus_ops` is the core vtable; `struct brcmf_bus` is the shared runtime object passed upward; `struct brcmf_bus_msgbuf` describes msgbuf/commonring topology; `BRCMF_*_MSGRING_*` constants encode the fixed ring IDs used by msgbuf firmware.
- Dependencies/configuration: pulls Linux device/firmware headers plus local `debug.h`; conditional registration stubs for `CONFIG_BRCMFMAC_SDIO`, `USB`, and `PCIE` let upper layers call uniform register/exit functions regardless of build.
- Integration role: upper layers use the inline wrappers (`brcmf_bus_txdata`, `brcmf_bus_rxctl`, `brcmf_bus_get_memdump`, `brcmf_bus_remove`, etc.) instead of touching backend ops directly; the header also exposes entry points from the common layer such as `brcmf_attach`, `brcmf_detach`, `brcmf_rx_frame`, and bus-state transition via `brcmf_bus_change_state`.
- Risks: several wrappers assume mandatory ops are populated (`txdata`, `txctl`, `rxctl`, `get_blob`) and will crash if a backend leaves them NULL; `bus_priv` is a transport-tagged union with no runtime discriminator beyond surrounding setup discipline; state and stats are shared across layers, so misuse around reset/remove paths can desynchronize the common driver from transport state.
- Study notes: read this as the ABI surface for all transport implementations. The wrapper behavior clearly distinguishes optional hooks (`preinit`, `gettxq`, `wowl_config`, `debugfs_create`, `reset`, `remove`) from mandatory ones.
