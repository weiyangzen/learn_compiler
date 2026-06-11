# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.c`
- Purpose: firmware interface layer for issuing ioctl/dcmd/iovar/bsscfg/xtlv operations with protocol serialization and uniform error handling.
- Important symbols: `brcmf_fil_cmd_data()` is the common engine over `brcmf_proto_set_dcmd/query_dcmd`; higher-level wrappers include `brcmf_fil_iovar_data_set/get()`, `brcmf_fil_bsscfg_data_set/get()`, and `brcmf_fil_xtlv_data_set/get()`. Buffer construction helpers are `brcmf_create_iovar()`, `brcmf_create_bsscfg()`, and `brcmf_create_xtlv()`.
- Dependencies: transport protocol hooks in `proto.h`, debug tracing, XTLV packing helpers, and shared `drvr->proto_buf` plus `proto_block` mutex from `core.h`.
- Integration role: nearly every visible subsystem uses this file to talk to firmware; it is the uniform marshaling and synchronization layer above raw protocol transport.
- Risks/study notes: all requests share a single `proto_buf` protected by `proto_block`, so callers must not expect parallel firmware transactions. If `ifp->fwil_fwerr` is set, raw firmware error codes are returned instead of Linux errno translation, which changes semantics for feature probing.
