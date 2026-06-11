# Research: sources/bpf-next/tools/tracing/rtla/example/timerlat_bpf_action.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/example/timerlat_bpf_action.c`
- Purpose: minimal sample BPF action program for timerlat threshold handling.
- Important symbols/config: tracepoint program `SEC("tp/timerlat_action") action_handler`, `preserve_access_index` event struct, `bpf_printk()` of `timer_latency`.
- Dependencies/integration: intended to be loaded by rtla through the BPF action map/tail-call mechanism in timerlat BPF mode.
- Risks/study notes: sample only logs to the BPF trace pipe; its event struct layout must stay compatible with the kernel-side timerlat action tracepoint ABI.
