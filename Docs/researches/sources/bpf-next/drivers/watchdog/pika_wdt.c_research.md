# Research: sources/bpf-next/drivers/watchdog/pika_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pika_wdt.c`
PIKA FPGA watchdog implemented as a miscdevice plus a software timer that keeps reloading a very short hardware watchdog by writing the FPGA reset-control register. Key pieces are `pikawdt_reset()` enabling/programming the watchdog in the FPGA, `pikawdt_ping()` doing periodic in-kernel keepalive, and bootstatus extraction from a second FPGA-mapped POST register area. Major risk: `pikawdt_release()` appears semantically inverted, deleting the internal ping timer only on unexpected close (`!expect_close`) and leaving it running after a magic close.
