# Research: sources/bpf-next/arch/powerpc/kernel/kprobes.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/kprobes.c`
Purpose: primary PowerPC kprobes implementation, including probe placement validation, copied-instruction execution, emulation/single-step flow, and fault handling.

Important symbols/configuration: `arch_prepare_kprobe()` validates alignment, prefixed-instruction boundaries, and single-step support before allocating an instruction slot; `kprobe_lookup_name()` is ABI-aware for PPC64 ABIv1/ABIv2 and ftrace locations; `kprobe_handler()` manages first-hit vs reentry behavior, tries `emulate_step()`, otherwise sets up single-step; `kprobe_post_handler()` and `kprobe_fault_handler()` restore state and integrate with exception tables.

Dependencies/integration: depends on text patching, instruction decode/emulation (`ppc_inst_*`, `emulate_step`, `can_single_step`), per-CPU current probe state, kallsyms/ftrace, and generic kprobe APIs.

Risks: prefixed instruction handling is critical on newer PPC; mixed ftrace-backed and trap-backed probes complicate previous-instruction checks; reentry paths intentionally suppress user handlers and only preserve probe machinery.

Study notes: understand three execution modes: direct emulation, copied-instruction single-step, and ftrace-backed entry probing; the ABI-specific symbol resolution logic matters for PPC64 module/function symbols.
