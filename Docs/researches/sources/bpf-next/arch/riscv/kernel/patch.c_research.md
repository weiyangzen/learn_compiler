# Research: sources/bpf-next/arch/riscv/kernel/patch.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/patch.c`
- Purpose: low-level text patching primitives for kernel/core/module text, including fixmap-based writable mappings and stop-machine coordination.
- Important symbols: `patch_insn_write()`, `patch_text_nosync()`, `patch_text()`, `patch_text_set_nosync()`, `riscv_patch_in_stop_machine`.
- Dependencies: fixmap, vmalloc-to-page for strict module RWX, icache flushing, stop_machine, `text_mutex`.
- Integration role: shared backend used by ftrace, jump labels, kprobes, alternatives, and other runtime text modifiers.
- Risks: only two pages can be patched at once in the MMU path, so callers depend on chunking logic. Locking is subtle because stop-machine callers do not hold `text_mutex` in the executing context, hence the special flag.
- Study notes: waiting CPUs in `patch_text_cb()` spin until the writer completes, then locally flush icache to observe the patch.
