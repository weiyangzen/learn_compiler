# Research: sources/bpf-next/drivers/power/reset/hisi-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/hisi-reboot.c`
Purpose: HiSilicon restart driver.

Important symbols/config: handler writes `0xdeadbeef` to a DT-specified `reboot-offset` within a mapped sysctrl block, then spins in `cpu_do_idle()` forever.

Dependencies/integration: OF MMIO mapping, restart notifier chain, ARM idle helper.

Risks/study notes: uses global `base` and `reboot_offset`; no unregister path or confirmation path exists, so if reset does not occur the CPU just idles indefinitely.
