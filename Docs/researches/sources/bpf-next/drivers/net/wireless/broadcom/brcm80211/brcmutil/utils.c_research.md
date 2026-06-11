# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/utils.c

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/utils.c`
- Purpose: shared packet-buffer, packet-queue, and revision-string utilities for Broadcom wireless drivers.
- Key symbols: SKB alloc/free wrappers `brcmu_pkt_buf_get_skb()` / `brcmu_pkt_buf_free_skb()`; packet queue operations `brcmu_pktq_*`; string formatters `brcmu_boardrev_str()` and `brcmu_dotrev_str()`; debug-only dump helpers.
- Dependencies/integration: depends on Linux SKB APIs and `brcmu_utils.h`; exported symbols form a reusable support library for multiple Broadcom drivers.
- Risks/study notes: `pq->hi_prec` is only lazily corrected in some paths, so code that reads it must tolerate staleness; `brcmu_pktq_pflush()` ignores its `dir` parameter in visible code; queue routines assume callers enforce locking if used concurrently.
