# Research: sources/bpf-next/drivers/iio/adc/xilinx-xadc.h

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/adc/xilinx-xadc.h`
- Purpose: shared ABI/header for the XADC driver family.
- Important symbols/config: `struct xadc`, `struct xadc_ops`, inline locked/unlocked register helpers, register addresses for XADC hardmacro configuration/thresholds, alarm masks, and sequencing constants.
- Dependencies: IIO forward declarations plus mutex/spinlock/interrupt primitives.
- Integration role: central contract between `xilinx-xadc-core.c` and `xilinx-xadc-events.c`; also captures device-family differences via `enum xadc_type` and ops callbacks.
- Risks: many channel/event mappings in the C files rely on these register/alarm constants staying synchronized with hardware documentation.
- Study notes: start here for register naming and shared state layout before reading the two implementation files.
