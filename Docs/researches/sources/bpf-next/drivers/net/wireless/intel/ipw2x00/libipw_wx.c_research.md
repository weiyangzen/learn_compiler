# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_wx.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_wx.c`
Purpose: Wireless Extensions control plane for scan results and security configuration.
Important symbols/configuration: `libipw_wx_get_scan`; `libipw_wx_set/get_encode`; `libipw_wx_set/get_encodeext`; scan entry formatter `libipw_translate_scan`; mode strings and signal-quality mapping logic.
Dependencies: WEXT event/ioctl APIs, `libipw` network cache, crypto registry (`request_module` for `libipw_crypt_*`), current `libipw_security` state.
Integration role: exposes scan cache and configures WEP/TKIP/CCMP keys/auth mode into both `libipw_security` and per-key crypto contexts; this is the main userspace-facing security entrypoint for these legacy drivers.
Risks/study notes: mixes policy and mechanism, e.g. deciding host crypto backend loading and security-level flags in ioctl handlers; scan reporting depends on fixed buffer sizing and can return `-E2BIG`; encode/encodeext flows must stay consistent with `ieee->sec`, `crypt_info`, and driver `set_security` callback.
