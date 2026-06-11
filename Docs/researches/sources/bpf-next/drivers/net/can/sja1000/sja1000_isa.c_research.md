# Research: sources/bpf-next/drivers/net/can/sja1000/sja1000_isa.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/sja1000_isa.c`
- Legacy ISA/platform wrapper for up to 8 manually-parameterized devices; exposes module params for port/mem/IRQ/clock/CDR/OCR/indirect mode, maps I/O or MMIO, installs direct or indirect register accessors, fills `sja1000_priv`, then registers via `register_sja1000dev()`.
- Risks/study notes: configuration is entirely user-supplied and errors surface late at probe; indirect I/O mode is serialized by per-device `indirect_lock`; clock is halved before storing into `can.clock.freq`; init path pre-creates platform devices before registering the platform driver.
