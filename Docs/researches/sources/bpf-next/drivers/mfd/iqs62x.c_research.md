# Research: sources/bpf-next/drivers/mfd/iqs62x.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/iqs62x.c`
Purpose: core MFD/firmware/IRQ driver for Azoteq IQS62x multifunction sensors, with per-product descriptors, async firmware loading, initialization replay, event decoding, and notifier-based fanout to subdrivers.  
Important symbols/configuration: `iqs62x_dev_desc` tables, firmware record parsing into `iqs62x_fw_blk` lists, `iqs62x_dev_init()`, threaded IRQ `iqs62x_irq()`, exported `iqs62x_events[]`, and completion-based gating around ATI and firmware load.  
Dependencies/integration: I2C regmap, request_firmware_nowait, blocking notifier chain, and MFD children such as `"iqs62x-keys"`, `"iqs621-als"`, `"iqs624-pos"`, `"iqs620a-pwm"`, `"iqs620at-temp"`.  
Risks/study notes: this file is stateful and timing-sensitive; initialization intentionally starts in streaming mode, caches reset/ATI events, and ignores most events until ATI completes.
