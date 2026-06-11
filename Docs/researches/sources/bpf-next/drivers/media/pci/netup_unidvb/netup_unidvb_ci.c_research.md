# Research: sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_ci.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_ci.c`
- Purpose: implements EN50221 CAM/CI support for the NetUP Universal Dual DVB-CI card, including slot reset, slot status polling, attribute/control-space access, interrupt acknowledge, and per-slot registration.
- Important symbols/config: CAM BAR1 offsets (`CAM0_*`, `CAM1_*`), shared control/status registers (`CAM_CTRLSTAT_READ_SET`, `CAM_CTRLSTAT_CLR`), CAM bit flags (`BIT_CAM_*`), and `CAM1_SHIFT` for slot 1 bit placement. `netup_unidvb_ci_register()` wires `struct dvb_ca_en50221` callbacks into `dev->ci[num]`.
- Dependencies/integration: depends on `netup_unidvb.h`, device MMIO windows (`bmmio0`, `bmmio1`), DVB CA core (`dvb_ca_en50221_*`), and the top-level ISR in `netup_unidvb_core.c`, which dispatches `NETUP_UNIDVB_IRQ_CI` to `netup_ci_interrupt()`.
- Risks/study notes: reset retries up to 3 times but still returns `0` even after timeout, so callers do not get a hard failure; slot APIs accept only `slot == 0` because each `dvb_ca_en50221` instance represents one physical slot; direct `u8 __force *` MMIO dereferences assume the BAR mapping is correct and ordered.
