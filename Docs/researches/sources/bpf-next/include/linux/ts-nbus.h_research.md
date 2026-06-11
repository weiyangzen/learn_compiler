# Research: sources/bpf-next/include/linux/ts-nbus.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/ts-nbus.h`
- Purpose: tiny interface for a `ts_nbus` transport with 8-bit addresses and 16-bit values.
- Important symbols/configuration: opaque `struct ts_nbus`, plus `ts_nbus_read()` and `ts_nbus_write()`.
- Dependencies: implicit dependence on integer typedefs from included compilation context; the header itself does not include `types.h`.
- Integration role: pure forward API for an NBUS-backed touchscreen or sensor-style subsystem.
- Risks: missing direct type includes means include-order matters; no semantics are documented for endianness or bus locking.
- Study notes: this is only an interface declaration, so real behavior must be learned from implementations.
