# Research: sources/bcc/libbpf-tools/cpufreq.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cpufreq.bpf.c`
- Purpose/role: samples current CPU frequency system-wide and per process using a perf-event program plus a CPU-frequency tracepoint.
- Key points: `freqs_mhz[MAX_CPU_NR]` and `syswide` live in BSS, `hists` aggregates per-comm samples, `cpu_frequency` updates per-CPU MHz, and `do_sample` buckets `freq_mhz / HIST_STEP_SIZE`; `clamp_umax` is an inline verifier-friendly bounds clamp. Risks/study notes: sample quality depends on the host exposing scaling frequency data and on perf sampling frequency chosen by userspace.
