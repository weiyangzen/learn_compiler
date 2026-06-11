# Research: sources/bpf-next/drivers/media/common/siano/smsdvb-main.c

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smsdvb-main.c`
- DVB adaptation layer for Siano cores: hotplug-registers a DVB adapter/frontend/demux, translates firmware stats into `dtv_frontend_properties`, issues tune/statistics requests, and forwards MPEG-TS data into the software demux; it depends on the core API, board helpers from `sms-cards.h`, and debugfs hooks from `smsdvb.h`.
- Important symbols are `smsdvb_hotplug()`, `smsdvb_onresponse()`, `smsdvb_set_frontend()`, the stats update helpers, and `smsdvb_send_statistics_request()`; study how a client initially registers for `MSG_SMS_DVBT_BDA_DATA` and later claims source ID `DVBT_BDA_CONTROL_MSG_ID` via `smsclient_sendrequest()`, and watch for risks like unlocked `feed_users`, reuse of completions for synchronous operations, and use of `uvalue` to carry signed dBm-style quantities before later casting them back.
