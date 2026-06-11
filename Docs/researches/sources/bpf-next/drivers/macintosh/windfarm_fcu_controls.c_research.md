# Research: sources/bpf-next/drivers/macintosh/windfarm_fcu_controls.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_fcu_controls.c`
- Purpose: discovers and exposes FCU-backed fan controls over I2C for PowerMac/Xserve systems, supporting both RPM and PWM fans.
- Key symbols: `wf_fcu_priv`, `wf_fcu_fan`, `wf_fcu_read_reg()/wf_fcu_write_reg()`, `wf_fcu_add_fan()`, `wf_fcu_lookup_fans()`, `wf_fcu_default_fans()`. Fan names are normalized from DT `location` strings.
- Dependencies/integration: depends on I2C, OF child nodes, and `windfarm_mpu.h` for per-CPU EEPROM min/max data. Controls are registered into the Windfarm core and then consumed by machine-specific PID loops.
- Risks: device-tree string matching is strict and table-driven; unsupported/misaligned `location` values simply drop fans. RPM encoding depends on `rpm_shift` read from FCU init. Current code assumes small register payloads; `wf_fcu_write_reg()` has a fixed stack buffer of 16 bytes.
