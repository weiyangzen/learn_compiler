# Research: sources/bpf-next/drivers/i2c/busses/i2c-kempld.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-kempld.c`
- Purpose: Kontron KEMPLD I2C bus driver layered on an MFD/PLD register block, implemented as a polled controller-side state machine.
- Important symbols/config: `struct kempld_i2c_data` tracks current message list, byte position, state enum, and whether hardware was already active; `kempld_i2c_process()` advances the transaction from address through read/write/stop.
- Dependencies/integration: depends on the `kempld` MFD API and shared PLD mutex, supports bus-frequency and mux behavior via module params, and registers a numbered adapter with optional fixed bus number.
- Risks/study notes: the state machine is sensitive to NACK/arbitration-lost transitions and uses repeated short sleeps until a 1-second timeout; initialization computes prescaler differently for `spec_major == 1`; suspend/resume reprogram controller state rather than preserving it.
