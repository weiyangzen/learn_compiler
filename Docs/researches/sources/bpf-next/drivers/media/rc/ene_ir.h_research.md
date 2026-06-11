# Research: sources/bpf-next/drivers/media/rc/ene_ir.h

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/ene_ir.h`
- Purpose: hardware register map, feature flags, debug macros, and private state for the ENE CIR driver.
- Important symbols: `ENE_FW1/ENE_FW2` bits, CIR config registers, fan-input sample format, hardware revision enums, and `struct ene_device`.
- Dependencies: spinlocks, completion, timer, rc-core-facing state stored in `struct ene_device`.
- Integration role: captures nearly all hardware ABI details used by `ene_ir.c`, including TX/RX state machines and buffer topology.
- Risks: many magic addresses and packed bit semantics; wrong interpretation breaks both ISR parsing and power/wakeup behavior.
- Study notes: `ENE_FW_SAMPLE_BUFFER` plus optional extra buffers define a firmware-owned ring, which explains the complicated pointer logic in the C file.
