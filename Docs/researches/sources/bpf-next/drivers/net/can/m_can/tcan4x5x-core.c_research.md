# Research: sources/bpf-next/drivers/net/can/m_can/tcan4x5x-core.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/tcan4x5x-core.c`
Purpose: SPI/TCAN4x5x transport-specific integration on top of the shared M_CAN core, including chip reset/power/GPIO/version logic, TCAN wrapper interrupt setup, wake handling, and mode transitions. Important symbols are TCAN register/bit definitions, `tcan4x5x_version_info`, regmap-backed `m_can_ops`, GPIO helpers (`check_wake`, reset, gpio validation), `tcan4x5x_init()/deinit()`, and `tcan4x5x_can_probe()`; dependencies include SPI, regmap, regulator, GPIO descriptors, DT properties, and exported M_CAN class helpers. Integration role: presents the TCAN wrapper as a peripheral transport with threaded IRQ plus rx-offload, while delegating actual CAN protocol handling to `m_can.c`. Risks: chip-specific wake/reset ordering, version-dependent pin availability, external clock range enforcement, and wrapper interrupt clearing are all hardware-coupled. Study note: read alongside `tcan4x5x-regmap.c` because all register access semantics come from that layer.
