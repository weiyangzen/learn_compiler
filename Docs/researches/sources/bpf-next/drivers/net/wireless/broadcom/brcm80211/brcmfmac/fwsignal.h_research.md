# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.h

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.h`
- Purpose: public API for the firmware-signalling subsystem and the FIFO numbering shared with firmware.
- Important symbols: `enum brcmf_fws_fifo` defines AC/BCMC/ATIM ordering; exported entry points cover attach/detach, skb queueing, header pull, tx processing, reorder handling, and bus-flow notifications.
- Dependencies/integration: consumers include core/proto/bus code; the header is intentionally thin and leaves most data structures opaque through `struct brcmf_fws_info *`.
- Risks/study notes: the FIFO numeric order is not cosmetic, since queue arrays and credit maps in `fwsignal.c` index directly by it; this header also assumes surrounding includes provide forward declarations for types like `struct sk_buff`.
