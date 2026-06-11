# Research: sources/bpf-next/drivers/power/reset/th1520-aon-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/th1520-aon-reboot.c`
Purpose: T-Head TH1520 restart/poweroff bridge to AON firmware RPC.

Important symbols/config: packed `th1520_aon_msg_empty_body` carries watchdog service/function IDs for poweroff or restart; probe registers both handlers at priority 200 and passes `adev->dev.platform_data` through as the RPC channel pointer.

Dependencies/integration: auxiliary bus, TH1520 AON firmware headers, and sys_off framework.

Risks/study notes: the platform-data contract is implicit and unchecked; `th1520_aon_call_rpc()` return status is ignored.
