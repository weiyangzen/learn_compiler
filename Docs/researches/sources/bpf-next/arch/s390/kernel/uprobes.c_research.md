# Research: sources/bpf-next/arch/s390/kernel/uprobes.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/uprobes.c`
- s390 uprobe/uretprobe backend, including XOL setup/teardown, PER interaction, notifier hooks, and emulation of PC-relative long instructions that cannot execute correctly from the XOL area.
- `arch_uprobe_pre_xol()` rejects 24/31-bit modes, saves PER/int-code state, redirects PSW to `xol_vaddr`, and enables single-step; `arch_uprobe_post_xol()` restores state and applies fixups for PSW-relative and branch cases.
- `arch_uprobe_exception_notify()` intercepts `DIE_BPT` and `DIE_SSTEP` for uprobe pre/post single-step notifiers.
- The emulation block centers on `handle_insn_ril()`, which decodes a subset of RIL loads/stores/compares and uses `get_user`/`put_user` plus `sim_stor_event()` to preserve PER semantics.
- Integration role: ties trap handling, single-step control-register updates, and generic uprobes together for s390 user processes.
- Risks/study notes: 24/31-bit modes are explicitly unsupported here; emulation only covers specific RIL opcodes; trap synthesis writes `regs->int_code` and reuses generic trap reporting paths.
