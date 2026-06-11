# Research: sources/bpf-next/drivers/media/cec/usb/pulse8/pulse8-cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/pulse8/pulse8-cec.c`
- Purpose: serio driver for Pulse-Eight USB/serial HDMI CEC dongles, including persistent configuration syncing, message framing/escaping, RX queueing, and asynchronous TX programming.
- Important symbols: protocol enum `pulse8_msgcodes`, framing constants `MSGSTART/MSGEND/MSGESC`, send helpers `pulse8_send_and_wait*`, workers `pulse8_tx_work_handler` and `pulse8_irq_work_handler`, parser `pulse8_interrupt`, setup/config functions, periodic EEPROM ping/work.
- Dependencies/integration: `serio`, workqueues, CEC core, module params `debug` and `persistent_config`. Adapter capabilities include physical address and monitor-all support.
- Risks: TX is serialized through workqueue state in `pulse8->tx_msg`; only one in-flight transmit is assumed. `pulse8_setup()` reads physical address expecting two bytes but requests size `1` in `pulse8_send_and_wait`, which is suspicious on visible code alone. Behavior differences across firmware versions are substantial, especially `<2` and `<10`.
- Study notes: driver distinguishes “controlled” versus “autonomous” dongle modes and can restore persistent config into kernel CEC state. Broadcast NACK notifications are treated as spurious and ignored.
