# Research: sources/bpf-next/drivers/macintosh/windfarm_mpu.h

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_mpu.h`
- Purpose: describes the G5 MPU EEPROM binary layout and provides `wf_get_mpu()` to fetch per-CPU calibration data from OF.
- Key symbols: `struct mpu_data` fields such as `ttarget`, `tmax`, `pid_gp/gr/gd`, fan min/max, and pump part-number bytes; `wf_get_mpu(int cpu)`.
- Dependencies/integration: consumed by FCU control setup and several machine-specific PID drivers (`pm72`, `rm31`). Path construction is hardcoded to `/u3@0,f8000000/i2c@f8001000/cpuid@a%d`.
- Risks: `wf_get_mpu()` returns a property pointer after dropping the node reference; the comment explicitly relies on PowerMac OF nodes being immutable. Structure layout is ABI-like and must match EEPROM byte ordering exactly.
