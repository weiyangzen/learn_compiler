# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.c`
- Purpose: implements a cfg80211 vendor command that forwards Broadcom dongle commands (`dcmd`) from userspace to firmware and streams the reply back over netlink.
- Important symbols/config: `brcmf_cfg80211_vndr_cmds_dcmd_handler()` validates the vendor payload, copies optional input data into a temporary buffer, dispatches via `brcmf_fil_cmd_data_set/get`, and chunks replies into `PAGE_SIZE - 0x100` netlink messages with attributes `BRCMF_NLATTR_DATA` and `BRCMF_NLATTR_LEN`.
- Dependencies/integration: depends on cfg80211 vendor command plumbing, `struct brcmf_vndr_dcmd_hdr` from `vendor.h`, and firmware I/O helpers from `fwil.h`.
- Risks: user-controlled `offset`/`len` handling is guarded, but the interface is intentionally raw; reply chunking means callers must reassemble multi-part responses; `ret_len` is trusted as requested output size and clamped only to `BRCMF_DCMD_MAXLEN`.
- Study notes: the code is a thin bridge, not policy-heavy; useful entrypoint for understanding firmware ioctl exposure to userspace.
