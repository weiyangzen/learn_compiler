# Research: sources/bpf-next/arch/arm64/kernel/probes/kprobes.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/kprobes.c`
Purpose: arm64 kprobes implementation covering probe preparation, breakpoint patching, XOL single-step setup, nested probe handling, fault handling, and kretprobe trampoline flow. Key symbols: per-CPU `current_kprobe`/`kprobe_ctlblk`, `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `kprobe_brk_handler()`, `kprobe_ss_brk_handler()`, `arch_prepare_kretprobe()`, and blacklist population. Dependencies: execmem, text patching, DAIF/debug monitor state, decoder/simulator layer, exception tables, and section boundaries. Integration: bridges generic kprobes to arm64 text patching and register semantics, using either simulation or executable XOL slots. Risks/study notes: nested probes are only tolerated in narrow states; IRQs are masked for XOL because state is per-CPU; blacklist coverage is critical to avoid probing entry/hyp paths.
