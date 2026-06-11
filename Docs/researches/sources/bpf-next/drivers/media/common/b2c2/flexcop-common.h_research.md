# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-common.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-common.h`
- Purpose: central private header for FlexCop-based DVB devices, defining core device/bus abstractions and exported subsystem interfaces.
- Important symbols: `struct flexcop_device`, `struct flexcop_dma`, `struct flexcop_i2c_adapter`, state flags, function pointers for bus-specific callbacks, DVB demux/net/frontend members, and exported helper prototypes across `flexcop-*` units.
- Dependencies/integration: depends on PCI, mutexes, DVB core types, and `flexcop-reg.h`; meant to be included by bus-specific PCI/USB implementations and shared helper files.
- Risks/study notes: legacy `err/info/warn` macro overrides use raw `printk` and can surprise readers. Architecture is callback-heavy: shared logic depends on bus implementations populating register/I2C/stream-control hooks correctly.
