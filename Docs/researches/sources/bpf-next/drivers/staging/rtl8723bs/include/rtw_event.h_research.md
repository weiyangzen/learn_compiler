# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_event.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_event.h`
- Purpose/role: firmware/driver event payload definitions for scan/join/STA/WMM notifications. It declares event structs like `survey_event`, `joinbss_event`, `stassoc_event`, callback descriptor `struct fwevent`, and small queue helpers for network/event nodes.
- Risks/study: event structs are message payload ABI shared with event handlers in MLME/ext code. Keep field sizes stable, especially MAC/cam-id/reason layouts.
