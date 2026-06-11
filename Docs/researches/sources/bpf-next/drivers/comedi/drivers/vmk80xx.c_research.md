# Research: sources/bpf-next/drivers/comedi/drivers/vmk80xx.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/drivers/vmk80xx.c`
Comedi low-level USB driver for Velleman K8055/VM110 and K8061/VM140 boards, abstracting model-specific packet formats for AI, AO, DI/DO, counters, and PWM. Important configuration is the `vmk80xx_boardinfo[]` table, model-specific register/command constants, endpoint discovery in `vmk80xx_find_usb_endpoints()`, and packet helpers `vmk80xx_read_packet()`/`vmk80xx_write_packet()`; it depends on Comedi USB support, USB interrupt/bulk messaging, and a semaphore (`limit_sem`) for request throttling. Integration role: `vmk80xx_auto_attach()` binds model data from USB IDs, allocates endpoint buffers, optionally resets K8055 hardware, and populates 5 or 6 Comedi subdevices. Risks/study notes: it uses synchronous USB messaging only, buffer contents are reused across ops and protected only by the semaphore, K8055 bit remapping for DI is board-specific and easy to misread, and some commands for K8061 are marked inactive/TODO, so feature surface exceeds robust implementation.
