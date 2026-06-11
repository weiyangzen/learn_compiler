# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.c`
- Purpose: A-MPDU aggregation engine for `brcmsmac`, including capability enabling, per-session frame accumulation/finalization, dynamic preload tuning based on TX underflows, and TX status processing with BA bitmap handling.
- Important symbols/config: `struct ampdu_info` is central state; `brcms_c_ampdu_attach()` initializes policy such as BA window sizes, retry limits, RX factor, and per-TID enablement; `brcms_c_ampdu_add_frame()` and `brcms_c_ampdu_finalize()` build aggregate TX descriptors; `brcms_c_ampdu_dotxstatus()` and `_complete()` process ACK/BA results and retries; FFPLD logic (`brcms_c_ffpld_*`) adapts preload size / max MPDUs.
- Dependencies/integration: tightly coupled to `d11txh`/TX status definitions from `d11.h`, rate helpers, SCB state, DMA queues, SHM accessors, tracepoints, and mac80211 TX status reporting.
- Risks: highly stateful and hardware-format-sensitive; retry and BA bitmap math depend on sequence modulo logic and descriptor conventions; underflow adaptation changes aggregation limits dynamically, which can mask root-cause performance issues; comments note inherited behavior that may be questionable.
- Study notes: separate three concerns when reading: policy/init, session builder (`reset/add/finalize`), and completion/retry logic; `brcms_ampdu_session` is the cleanest entrypoint for understanding data flow.
