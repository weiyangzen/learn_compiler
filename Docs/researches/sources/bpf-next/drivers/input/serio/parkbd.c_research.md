# Research: sources/bpf-next/drivers/input/serio/parkbd.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/parkbd.c`
Purpose: parallel-port adapter driver bit-banging XT/AT keyboard signals through parport control/status lines.  
Important symbols/configuration: module params `port` and `mode`; global transmit/receive shift state (`parkbd_buffer`, `parkbd_counter`, `parkbd_writing`); interrupt callback from parport clocks bits in or out.  
Dependencies/integration: depends on parport core and exposes one serio port whose type is `SERIO_8042` for AT mode or `0` for XT mode.  
Risks/study notes: implementation is entirely global and single-device; timing relies on parport IRQ cadence and `jiffies` timeouts; good file for studying legacy bit-serial emulation rather than reusable serio design.
