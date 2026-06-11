# Research: sources/bpf-next/tools/gpio/gpio-sloppy-logic-analyzer.sh

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/gpio-sloppy-logic-analyzer.sh`
- Shell helper around the kernel “sloppy GPIO logic analyzer” debugfs interface. It isolates a CPU, configures sampling rate/buffer size/trigger, kicks capture in the background, then packages debugfs output into a Sigrok `.sr` zip.
- Important functions: `parse_si()`, `init_cpu()`, `parse_triggerdat()`, and `do_capture()`. Dependencies are explicit: debugfs under `/sys/kernel/debug/gpio-sloppy-logic-analyzer`, cpusets/cgroup mounts, `taskset`, `zip`, `ip`, `ps`, and writable sysfs/debugfs knobs.
- Risks/study notes: this script mutates system CPU affinity, IRQ affinity, workqueue masks, RCU stall behavior, and cpufreq governor, so it is operationally invasive. Trigger encoding is byte-oriented and capped at `max_chans=8`.
