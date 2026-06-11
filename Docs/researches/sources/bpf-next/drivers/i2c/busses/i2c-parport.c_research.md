# Research: sources/bpf-next/drivers/i2c/busses/i2c-parport.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-parport.c`
- Purpose: bit-banged I2C over legacy parallel ports, parameterized by adapter wiring templates. It is essentially a bridge from parport GPIO-like lines into `i2c-algo-bit`.
- Key symbols/config: `struct adapter_parm` table describes per-adapter line mappings/inversions, unified `line_set()/line_get()`, and attach/detach logic registering an `i2c_adapter` per matched parport. Module params `parport[]` and `type` select ports and cable type.
- Dependencies/integration/risk: depends on parport core, `i2c-algo-bit`, and optional SMBus alert via `i2c_new_smbus_alert_device()`. Main risk is that behavior is entirely wiring-template-driven and global `type` applies to all attached ports; incorrect template selection will silently produce bad bus signaling.
