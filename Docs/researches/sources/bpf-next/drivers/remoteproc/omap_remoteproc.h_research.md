# Research: sources/bpf-next/drivers/remoteproc/omap_remoteproc.h

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/omap_remoteproc.h`
- Purpose: shared mailbox protocol definitions for OMAP remoteproc/rpmsg peers.
- Important symbols/config: `enum omap_rp_mbox_messages` reserves high `0xFFFFFFxx` values for ready/pending/crash/echo/abort and suspend lifecycle events, ending with `RP_MBOX_END_MSG`.
- Dependencies/integration: used by `omap_remoteproc.c` to interpret incoming mailbox messages and to emit suspend/echo requests.
- Risks/study notes: driver logic treats values in `[RP_MBOX_READY, RP_MBOX_END_MSG)` as control-plane/non-vring payloads, so protocol compatibility with remote firmware is essential.
