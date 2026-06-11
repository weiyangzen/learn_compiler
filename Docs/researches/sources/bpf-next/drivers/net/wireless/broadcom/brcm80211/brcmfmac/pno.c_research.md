# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.c

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.c`
- Purpose: preferred network offload / scheduled-scan orchestration for cfg80211 requests, including multi-request “bucket” composition for gscan-capable firmware.
- Important symbols/configuration: `struct brcmf_pno_info` stores active sched-scan requests; `BRCMF_PNO_MAX_BUCKETS` bounds simultaneous requests; `brcmf_pno_prep_fwconfig()` computes a common base scan period with `gcd()` and translates each request into firmware bucket cadence; `brcmf_pno_set_random()` programs randomized MAC scanning.
- Integration role: called from cfg80211-facing code to start/stop scheduled scans, attach/detach PNO state, publish wiphy limits, and later map firmware bucket indices back to Linux request IDs or match scan results to buckets.
- Dependencies: firmware iovar interface (`brcmf_fil_iovar_*`), cfg80211 request structures, firmware PNO/gscan structs from `fwil_types.h`, and random/MAC helpers from the kernel.
- Key flows: requests are stored in `reqs[]`, full firmware state is rebuilt on each add/remove, firmware is cleaned with `pfn=0` + `pfnclear`, then channel config, gscan bucket config, random MAC config, and SSID/BSSID match sets are programmed before re-enabling `pfn`.
- Risks: request storage is mutex-protected, but `brcmf_pno_store_request()` checks fullness before taking the lock, so saturation races are theoretically possible. Rebuild-on-change is simple but can briefly tear down scanning. Matching logic is SSID/BSSID based only; overlapping match sets across requests intentionally produce bucket bitmaps rather than uniqueness.
- Study notes: read `brcmf_pno_config_sched_scans()` as the main orchestration entry. The firmware ABI is mostly driven by iovar names: `"pfn_set"`, `"pfn_cfg"`, `"pfn_gscan_cfg"`, `"pfn_add"`, `"pfn_add_bssid"`, `"pfn_macaddr"`.
