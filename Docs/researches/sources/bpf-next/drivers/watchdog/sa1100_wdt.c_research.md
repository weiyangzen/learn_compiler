# Research: sources/bpf-next/drivers/watchdog/sa1100_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sa1100_wdt.c`
- Purpose/integration: legacy miscdevice watchdog built on SA11x0/PXA OS timer channel 3 rather than a dedicated watchdog IP block.
- Key symbols/config: open programs `OSMR3`, clears `OSSR_M3`, enables watchdog match in `OWER` and interrupt in `OIER`; timeout is stored as `pre_margin = oscr_freq * seconds`; `boot_status` comes from platform data.
- Risks/study notes: hardware cannot be disabled once opened, and release explicitly warns; global `reg_base`/`clk` mean single-instance assumptions; ioctl timeout validation guards against 32-bit match overflow.
