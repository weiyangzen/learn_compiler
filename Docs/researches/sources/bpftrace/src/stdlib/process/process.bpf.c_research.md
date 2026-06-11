# Research: sources/bpftrace/src/stdlib/process/process.bpf.c

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/process/process.bpf.c`
Purpose: tiny BPF stdlib wrapper around process/thread signal helpers. Important symbols: `__signal_process` -> `bpf_send_signal`, `__signal_thread` -> `bpf_send_signal_thread`. Dependencies: kernel/asm errno and type headers plus `<bpf/bpf_helpers.h>`. Integration role: gives bpftrace stdlib functions for sending signals from BPF programs. Risks/study notes: return values are raw helper status codes; the file itself adds no validation or policy.
