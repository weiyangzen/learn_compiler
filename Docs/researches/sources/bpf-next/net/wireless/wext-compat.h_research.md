# Research: sources/bpf-next/net/wireless/wext-compat.h

Source group: `group-004157-893af851014e`
Grouped report: `Docs/researches/groups/group-004157-893af851014e_research.md`

## `sources/bpf-next/net/wireless/wext-compat.h`

- Purpose: internal header for the WEXT compatibility layer. It declares the managed-mode and IBSS-mode helper entrypoints, generic WEXT helpers, the `cfg80211_wext_freq()` parser, and the exported `cfg80211_wext_handler`.
- Important symbols/configuration: prototypes for `cfg80211_ibss_wext_*`, `cfg80211_mgd_wext_*`, `cfg80211_wext_siwmlme`, `cfg80211_wext_siwgenie`, `cfg80211_wext_freq`, and `extern const struct iw_handler_def cfg80211_wext_handler`.
- Dependencies: only `net/iw_handler.h` and `linux/wireless.h`, which keeps the interface lightweight and WEXT-specific.
- Integration role: this header is the local contract between `wext-compat.c` and the other mode-specific WEXT implementation units. It avoids exposing those helper declarations through broader cfg80211 public headers.
- Risks: the API is intentionally legacy-bound. Every prototype uses WEXT request structures and raw `char *extra` buffers, so correctness depends on strict agreement with old ioctl calling conventions rather than type-rich modern interfaces.
- Study notes: there is no inline logic here; the value is in understanding module boundaries. Managed (`mgd`) and IBSS helpers are deliberately split out, while the shared handler table lives in `wext-compat.c`.
