# Research: sources/bpf-next/tools/thermal/thermometer/thermometer.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/thermometer/thermometer.c`
- Purpose: configurable thermal-zone temperature recorder that polls `/sys/class/thermal`, writes timestamped traces, and can optionally launch/stop a child workload.
- Important symbols: `struct options`, `struct tz_regex`, `struct configuration`, `struct tz`, `struct thermometer`; config helpers `configuration_init()`, discovery/setup `thermometer_init()` / `thermometer_start()`, runtime control `thermometer_execute()`, `thermometer_wait()`, `thermometer_stop()`.
- Dependencies: `libconfig`, regex, timerfd/signalfd, shared `mainloop` and `uptimeofday` utilities, Linux thermal sysfs.
- Integration role: a data-capture frontend built on the reusable thermal utility library rather than the netlink thermal library.
- Risks: multiple unchecked allocations/IO paths. `sprintf`, `strcpy`, and `asprintf` are used on path/name data. `mainloop` registrations and allocated regex/name arrays are never freed. Long option entry for `--syslog` incorrectly uses `required_argument` even though the handler expects a flag.
- Study notes: configuration is regex-based per thermal-zone type; each matched zone gets its own `timerfd` and output file with `timestamp(ms) temp` rows.
