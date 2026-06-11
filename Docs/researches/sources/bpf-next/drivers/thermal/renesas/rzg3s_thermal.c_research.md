# Research: sources/bpf-next/drivers/thermal/renesas/rzg3s_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/renesas/rzg3s_thermal.c`
- Purpose/integration: Simpler Renesas RZ/G3S thermal driver that uses an IIO channel named `tsu` for raw samples while controlling TSU enable/output bits via MMIO; exposes one thermal zone with `.get_temp` and `.change_mode`.
- Key points/risks/study: `rzg3s_thermal_get_temp()` averages 8 raw reads with mandated microsecond delays and converts via fixed calibration formula using OTP or software fallback trim; PM is autosuspend-only plus system sleep reset handling. Risk: `rzg3s_thermal_set_mode()` silently returns on PM failure, while `change_mode()` still updates `priv->mode`, so software state can diverge from hardware.
