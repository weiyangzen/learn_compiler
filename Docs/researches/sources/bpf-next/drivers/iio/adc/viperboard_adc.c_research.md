# Research: sources/bpf-next/drivers/iio/adc/viperboard_adc.c

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/adc/viperboard_adc.c`
- Purpose: minimal USB-backed IIO ADC driver for the Nano River Viperboard, exposing four raw voltage channels.
- Important symbols/config: `struct vprbrd_adc_msg` is the control-transfer payload; `vprbrd_iio_read_raw()` sends `VPRBRD_ADC_CMD_GET` then reads the reply from the shared `vb->buf`.
- Dependencies: parent `vprbrd` MFD/USB device (`linux/mfd/viperboard.h`), platform child device, IIO direct mode only.
- Integration role: thin adapter from Viperboard USB control messages to IIO `RAW` reads; no buffering, scaling, or events.
- Risks: error handling keeps `*val = admsg->val` before final USB receive error check; correctness relies on parent-level serialization via `vb->lock` and shared buffer ownership.
- Study notes: this file is intentionally small; most protocol constants and lifecycle behavior live in the parent Viperboard MFD code, not here.
