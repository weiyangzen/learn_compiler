# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.h

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.h`
- Purpose: configuration header for the MSGBUF transport, exposing ring depths, item sizes, buffer-address ABI, and attach/rx-trigger APIs.
- Important symbols: `BRCMF_H2D_*` / `BRCMF_D2H_*` ring constants, `struct msgbuf_buf_addr`, and the transport entry points under `CONFIG_BRCMFMAC_PROTO_MSGBUF`.
- Dependencies/integration: shared by `msgbuf.c` and bus/proto setup code; the numeric item sizes are firmware-facing layout contracts, not tuning hints.
- Risks/study notes: version-specific size constants (`*_PRE_V7`) exist even though this subset does not show the selection logic; if the wrong size is chosen elsewhere, the entire ring protocol breaks. When the config is disabled, attach/detach collapse to no-ops.
