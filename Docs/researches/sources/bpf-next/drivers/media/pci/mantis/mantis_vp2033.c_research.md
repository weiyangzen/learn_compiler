# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp2033.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp2033.c`
- **Purpose/integration:** Board support for VP-2033 DVB-C with fallback attach to `tda10021` or `tda10023`, plus a CU1216 tuner programming callback and `read_pwm()` helper sourced from EEPROM/I2C address `0x50`.
- **Risks/study notes:** Frontend attach is dual-path and uses the same tuner callback afterward. `read_pwm()` silently falls back to `0x48` if the EEPROM read fails or returns `0xff`, so tuning can proceed with a guessed calibration value.
