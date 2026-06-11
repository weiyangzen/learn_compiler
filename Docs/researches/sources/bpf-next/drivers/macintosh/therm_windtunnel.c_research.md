# Research: sources/bpf-next/drivers/macintosh/therm_windtunnel.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/therm_windtunnel.c`
Purpose: thermal controller for the G4 “windtunnel” using a DS1775 thermostat plus ADM1030 fan controller.

Important symbols/configuration: global singleton state `x`; empirical `fan_table[]`; control loop `control_loop()`; probe helpers `attach_fan()` and `attach_thermostat()`; OF platform driver `therm_of_driver`.

Dependencies: I2C, OF platform device creation, kernel thread, PowerMac model checks, direct chip register read/write helpers.

Integration role: on matching thermal design (`thermal-info.id == 3` and `PowerMac3,6`), creates a `"temperature"` platform device, scans I2C buses for the needed chips, then runs a periodic thread that tunes one fan based on CPU temperature thresholds and hysteresis.

Risks: singleton global design, no per-device isolation; chip discovery scans buses by address and adapter name heuristic (`"uni-n"`); thread lifecycle is tied to client removal order; comments note tuning is empirical and validated on one model.

Study notes: sysfs exports only CPU and case temperature; hardware setup lowers DS1775 THERM thresholds from default 80C to 75C/70C when applicable; fan setting printed as `11 - fan_setting`.
