# Research: sources/bpf-next/drivers/platform/mips/cpu_hwmon.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/mips/cpu_hwmon.c`
- Purpose: Loongson CPU temperature hwmon driver plus a simple thermal shutdown watchdog.
- Key symbols: `loongson3_cpu_temp()` reads either CSR temperature (`LOONGSON_CSR_CPUTEMP`) or legacy `LOONGSON_CHIPTEMP(cpu)` and converts based on PRID revision; sysfs attrs `temp[1-4]_{input,label}` are gated by `nr_packages`; `CPU_THERMAL_THRESHOLD` is fixed at `90000` mC.
- Dependencies: Loongson platform headers (`loongson.h`, `boot_param.h`, `loongson_hwmon.h`, `loongson_regs.h`), hwmon core, delayed work, reboot/poweroff path.
- Integration role: `loongson_hwmon_init()` computes package count from `loongson_sysconf`, registers a hwmon device, and starts a 5-second periodic thermal check after an initial 20-second delay.
- Risks/study notes: temperature conversion is revision-specific and partly heuristic; only one sensor is exported per package by design; no hysteresis or rate limiting before `orderly_poweroff(true)`.
