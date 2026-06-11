# Research: sources/bpf-next/include/linux/mfd/viperboard.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/viperboard.h`
- Purpose: USB transport/header definitions for the Viperboard multi-function device.
- Important symbols: USB endpoint IDs, I2C frequency and command constants, vendor request numbers, packed request/response structs for I2C traffic, and top-level `struct vprbrd`.
- Dependencies/integration: depends on USB core and exposes a `platform_device` inside the parent object for child registration.
- Risks: protocol structs are packed and size-sensitive; several fields are labeled `unknown`, which signals partially reverse-engineered or opaque firmware behavior; one shared buffer is reused under a mutex for all traffic.
- Study notes: the transport is USB-first, with I2C tunneled over vendor control/bulk messages rather than native bus objects.
