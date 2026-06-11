# Research: sources/bpf-next/arch/s390/kernel/kprobes.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/kprobes.c`
Purpose: s390 kprobes backend, including instruction slot copying, breakpoint arm/disarm, single-step via PER, nested probe handling, and exception notifier integration.

Important symbols/configuration: per-CPU `current_kprobe` and `kprobe_ctlblk`; `alloc_insn_page()` uses `execmem_alloc(EXECMEM_KPROBES)` and marks pages ROX; `copy_instruction()` rewrites long PC-relative displacements when moving instructions to slots; breakpoint arm/disarm uses `BREAKPOINT_INSTRUCTION`; single-step is driven by control registers 9-11 and `PSW_MASK_PER`.

Dependencies: disassembler helpers (`insn_length`, `probe_is_*`, `probe_get_fixup_type`), text patching, stop_machine fallback when sequential instruction replacement is unavailable, die notifier events `DIE_BPT`/`DIE_SSTEP`/`DIE_TRAP`, exception fixup machinery.

Integration role: plugs into generic kprobes with arch callbacks (`arch_prepare_kprobe`, `arch_arm_kprobe`, `kprobe_exceptions_notify`, etc.); blacklists irq entry text with `arch_populate_kprobe_blacklist()`.

Risks: reentry on the single-step path is treated as fatal `BUG()`; `can_probe()` depends on instruction-boundary reconstruction and explicitly refuses ambiguous `0x0000` instructions unless they are an existing kprobe breakpoint; single-step temporarily disables I/O/external interrupts in the PSW.

Study notes: the core flow is `kprobe_handler` -> copied instruction single-step -> `post_kprobe_handler`; `resume_execution()` is where slot-relative execution is mapped back to original-text semantics.
