# Research: sources/bpf-next/drivers/media/cec/usb/rainshadow/rainshadow-cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/rainshadow/rainshadow-cec.c`
- Purpose: serio driver for RainShadow HDMI CEC adapters using an ASCII protocol with `! ... ~` command framing and `? ... \r` replies/events.
- Important symbols: `struct rain`, `rain_process_msg`, `rain_irq_work_handler`, `rain_interrupt`, `rain_send_and_wait`, `rain_setup`, adapter ops.
- Dependencies/integration: `serio`, workqueue, CEC core, spinlocked character ring buffer plus command parser.
- Risks: higher-level CEC protocol support is explicitly disabled in comments. Driver treats several abnormal TX statuses as low-drive. Setup obtains firmware/config but does not appear to propagate persistent logical-address/PA info into `log_addrs`/`pa`.
- Study notes: RX/TX event distinction is based on command prefix (`REC` vs `STA`). Transmit path sends command and relies on later async status report rather than synchronous acknowledgement.
