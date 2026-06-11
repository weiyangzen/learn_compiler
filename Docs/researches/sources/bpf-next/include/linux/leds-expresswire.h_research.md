# Research: sources/bpf-next/include/linux/leds-expresswire.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/leds-expresswire.h`
Shared protocol abstraction for Kinetic ExpressWire LED controllers. It defines timing parameters, common GPIO-backed properties, and three protocol operations: `expresswire_power_off()`, `expresswire_enable()`, and `expresswire_write_u8()`.

This is binary/protocol-relevant because timings are part of the wire encoding. Risks are hardware sensitivity to the `expresswire_timing` values and GPIO ownership/lifetime, since the protocol is implemented by precise GPIO pulsing.
