# Research: sources/bpf-next/drivers/media/radio/si470x/radio-si470x-usb.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x-usb.c`
- Purpose: USB HID transport backend for Si470x reference-design radios, including register-report access, scratch-page version reads, LED control, and interrupt-URB-driven RDS/status updates.
- Key symbols/config: HID report IDs `1..23` define the transport ABI; `si470x_get_report()/set_report()` back the register operations; `si470x_int_in_callback()` consumes periodic status/RDS reports; `si470x_set_led_state()` and scratch-page version reads are USB-only extensions; module params `radio_nr`, `usb_timeout`, `rds_buf`, `max_rds_errors`.
- Dependencies/integration: reuses the common core, V4L2 templates, and USB interrupt/control transfers; probe includes a Raremono-vs-Si470x discriminator because one USB ID pair is shared.
- Risks/study notes: unlike the I2C path, the device is started in probe and open/release just manage V4L2 file handles, so lifetime/power behavior differs by transport; the interrupt callback updates shared register cache and RDS buffer asynchronously with minimal locking; LED/report protocol details are a useful source if firmware compatibility questions come up.
