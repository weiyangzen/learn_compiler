# Research: sources/bpf-next/include/uapi/linux/bpf_perf_event.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/bpf_perf_event.h`
Provides the perf-event-side context object exposed to BPF programs attached to perf events. The only exported type is `struct bpf_perf_event_data`, combining `bpf_user_pt_regs_t` from `asm/bpf_perf_event.h` with `sample_period` and `addr`. Its dependency on an arch-specific asm header is the important integration point: register layout is architecture-defined, while the wrapper struct is UAPI-stable. Study note: any userspace or BPF-side decoding must respect the arch-specific register type and not assume a generic register file shape.
