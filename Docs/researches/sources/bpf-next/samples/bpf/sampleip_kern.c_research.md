# Research: sources/bpf-next/samples/bpf/sampleip_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sampleip_kern.c`
Perf-event BPF program that samples instruction pointers (`PT_REGS_IP`) and increments a hash-map counter per IP. Important symbols are `ip_map`, `MAX_IPS`, and `SEC("perf_event") do_sample`. Dependencies are perf event context layout and BPF helpers. Integration role is the minimal kernel-side collector for the instruction-pointer sampling userspace tool. Risk is map capacity saturation and lack of any filtering beyond sample source.
