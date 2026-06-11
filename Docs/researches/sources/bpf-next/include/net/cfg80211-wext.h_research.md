# Research: sources/bpf-next/include/net/cfg80211-wext.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/cfg80211-wext.h`
Purpose: transitional API exposing Wireless Extensions handlers implemented on top of cfg80211 for drivers not fully converted away from WEXT.

Important symbols/configuration: prototypes for standard WEXT operations such as `cfg80211_wext_giwname`, `siwmode/giwmode`, `siwscan/giwscan`, range/RTS/frag/retry getters/setters.

Dependencies: `struct net_device`, Wireless Extensions request types (`struct iw_request_info`, `union iwreq_data`), and `net/iw_handler.h`.

Integration role: adapter layer between legacy WEXT ioctl-style driver interfaces and cfg80211-backed implementations. Drivers can plug these handlers into their wireless extension tables instead of implementing each one independently.

Risks: WEXT is legacy and semantically narrower than cfg80211/nl80211, so translation gaps or partially supported operations are likely. This header exposes only prototypes, meaning behavior differences depend entirely on implementation elsewhere.

Study notes: treat this as a compatibility shim surface. The repeated function naming mirrors WEXT command families, which helps map old driver hooks to cfg80211-backed helpers.
