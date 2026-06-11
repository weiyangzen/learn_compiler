# Research: sources/bcc/libbpf-tools/cpufreq.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cpufreq.c`
- Purpose/role: opens perf events on each CPU, seeds the BSS frequency array from sysfs, loads/attaches the BPF programs, then prints linear histograms.
- Key points: `open_and_attach_perf_event()` attaches `obj->progs.do_sample` per CPU, `init_freqs_mhz()` reads `/sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq`, and `print_linear_hists()` prints per-comm plus `syswide` histograms. Risks/study notes: the tool assumes CPUFreq support and a bounded `MAX_CPU_NR`; without sysfs frequency files the tool fails even if BPF attaches.
