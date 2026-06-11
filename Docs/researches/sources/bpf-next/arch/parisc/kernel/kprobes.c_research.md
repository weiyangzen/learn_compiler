# Research: sources/bpf-next/arch/parisc/kernel/kprobes.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/kprobes.c`
- Purpose: PA-RISC kprobes/kretprobes implementation, including breakpoint insertion, single-step emulation via out-of-line instruction slots, and trampoline-based return probes.
- Important symbols/config: per-CPU `current_kprobe` and `kprobe_ctlblk`; `arch_prepare_kprobe()` allocates an instruction slot and appends `PARISC_KPROBES_BREAK_INSN2`; `parisc_kprobe_break_handler()` sets up single-step or recursive-probe handling; `parisc_kprobe_ss_handler()` restores the original execution flow after executing the copied instruction; `trampoline_p` and `__kretprobe_trampoline()` support kretprobes.
- Dependencies: depends on instruction-slot management, text patching, cache flushes, and PA-RISC branch semantics via `iaoq`/`iir`.
- Integration role: implements the arch-specific part of dynamic instrumentation, and `ftrace.c` can route kprobes through ftrace when `CONFIG_KPROBES_ON_FTRACE` is enabled.
- Risks/study notes: branch recovery after single-step distinguishes absolute branch opcodes (`BE`, `BE,L`, `BV`, `BVE`) from relative flow; recursive probes are handled by saving/restoring prior probe state instead of invoking handlers; probes require 4-byte alignment.
