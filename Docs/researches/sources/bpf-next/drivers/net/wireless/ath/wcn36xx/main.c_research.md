# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/main.c

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/main.c`
- Purpose: the mac80211/platform-driver entry point. It registers bands/rates/capabilities, binds platform resources, bridges ieee80211 callbacks to Qualcomm SMD/HAL/DXE helpers, and manages runtime state such as scanning, keys, power save, and suspend/resume.
- Important symbols/config: channel/rate tables `wcn_{2,5}ghz_channels` and `wcn_{2,5}ghz_rates`; `wcn_band_{2,5}ghz` HT/VHT capability templates; `wcn36xx_ops` as the mac80211 callback table; `wcn36xx_start()/stop()` for device lifetime; `wcn36xx_hw_scan()` and software-scan helpers; `wcn36xx_set_key()` for cipher mapping and TKIP MIC byte reordering; `wcn36xx_init_ieee80211()` for wiphy feature exposure; `wcn36xx_platform_get_resources()` and `wcn36xx_probe()` for DT/MMIO/IRQ/SMD setup.
- Dependencies: heavy use of mac80211/cfg80211, platform/OF, RPMsg/WCNSS, Qualcomm SMEM state, IPv6, and internal helpers from `wcn36xx.h`, `firmware.h`, `testmode.h`, DXE, PMC, and SMD/HAL code not shown here.
- Integration role: this is the orchestration layer. It decides when to open/close SMD, load NV, exchange firmware caps, initialize DMA, push BSS/STA/key/channel/power state into firmware, and expose device capabilities upward to mac80211 userspace flows.
- Risks/study notes: several behaviors are gated by runtime firmware/chip revision (`rf_id`, `is_pronto_v3`, feature caps), so compatibility logic is distributed rather than centralized. Hardware-scan offload is capped at 48 channels here even though HAL structs support 80-channel lists, which suggests either a firmware quirk or conservative limitation. The multicast prepare/configure path passes an allocated pointer through a `u64` callback token, which is standard for mac80211 but worth noticing. Static band objects are mutated at init time for VHT support, so multi-device heterogeneity would be fragile if this driver ever supported mixed chip instances in one kernel.
