# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-cpu.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-cpu.c`
- Purpose: Trigger family for per-CPU and aggregate CPU activity indication.
- Important symbols/config: per-CPU `struct led_trigger_cpu`, exported `ledtrig_cpu(enum cpu_led_event)`, aggregate trigger `trig_cpu_all`, names `"cpu"` and `"cpu0"`..`"cpu7"`.
- Dependencies/integration: ties into syscore suspend/resume/shutdown and CPU hotplug via `cpuhp_setup_state()`.
- Risks/study notes: only the first eight per-CPU triggers are registered even if `CONFIG_NR_CPUS` is much larger; later CPUs contribute only to the aggregate trigger.
