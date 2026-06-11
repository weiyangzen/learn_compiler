# Research: sources/bpf-next/drivers/input/serio/maceps2.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/maceps2.c`
Purpose: SGI O2 MACE PS/2 controller driver exposing two serio ports via a platform device wrapper.  
Important symbols/configuration: static `port_data[2]`, `maceps2_port[2]`, and synthetic `maceps2_device`; per-port open requests IRQ and toggles control bits, write polls `PS2_STATUS_TX_EMPTY`, RX ISR forwards bytes without error decoding.  
Dependencies/integration: depends on MACE hardware globals and platform-device self-registration; integrates with serio as two `SERIO_8042` ports.  
Risks/study notes: global static design assumes a single controller instance; interrupts are requested only on port open rather than probe; timeout/error reporting is minimal, so transport faults mostly surface as failed writes or missing input.
