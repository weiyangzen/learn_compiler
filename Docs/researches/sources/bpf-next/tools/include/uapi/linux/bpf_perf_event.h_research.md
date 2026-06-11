# Research: sources/bpf-next/tools/include/uapi/linux/bpf_perf_event.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/bpf_perf_event.h`
Purpose: exposes the perf-event context payload visible to BPF programs attached to perf events. The key ABI symbol is `struct bpf_perf_event_data` with `regs`, `sample_period`, and `addr`, and it depends on `asm/bpf_perf_event.h` for `bpf_user_pt_regs_t`. Integration role: architecture-specific register layout is delegated to the asm header while this file standardizes the enclosing event record. Risks/study notes: register ABI is architecture-dependent, so any consumer interpreting `regs` must pair this with the correct asm definition.
