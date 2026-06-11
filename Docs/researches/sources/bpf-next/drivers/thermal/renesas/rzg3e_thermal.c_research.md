# Research: sources/bpf-next/drivers/thermal/renesas/rzg3e_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/renesas/rzg3e_thermal.c`
- Purpose/integration: Renesas RZ/G3E/RZT2H TSU platform driver; maps TSU MMIO, reads trim either from DT syscon (`renesas,tsu-trim`) or SiP SMC, registers one DT thermal zone plus hwmon, and relies heavily on runtime PM and reset control.
- Key points/risks/study: Core symbols are `rzg3e_thermal_priv/info`, `rzg3e_thermal_power_on/off()`, linear code/temp conversion helpers, IRQ compare handling, and PM callbacks; probe validates trim values and clock minimum (`24 MHz`). Risks: SMC trim path has no explicit firmware error check, `set_trips()` depends on compare IRQ plus conversion kick rather than continuous monitoring, and correctness is tightly coupled to datasheet timing/register sequencing.
