# Research: sources/bpf-next/kernel/events/uprobes.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/events/uprobes.c`
Purpose: core user-space probe implementation. It manages probe registration by inode/offset, breakpoint insertion/removal in mapped user pages, execute-out-of-line (XOL) single-step handling, and uretprobe return tracking.

Important symbols/configuration:
- `struct uprobe`: tree node keyed by `(inode, offset)`, consumer lists, refcounting, and arch-owned instruction/XOL state.
- Global structures: `uprobes_tree`, `uprobes_treelock` + `uprobes_seqcount`, `dup_mmap_sem`, `uretprobes_srcu`, delayed ref-counter list/mutex.
- Breakpoint patching pipeline: `prepare_uprobe()`, `set_swbp()`, `set_orig_insn()`, `uprobe_write()`, `__uprobe_write()`.
- Registration lifecycle: `alloc_uprobe()`, `insert_uprobe()`, `consumer_add()/consumer_del()`, `uprobe_register()`, `uprobe_unregister_nosync()`, `uprobe_apply()`.
- MM/VMA integration: `build_map_info()`, `register_for_each_vma()`, `uprobe_mmap()`, `uprobe_munmap()`, delayed ref-counter support.
- XOL and runtime handling: `get_xol_area()`, `xol_get_insn_slot()`, `pre_ssout()`, `handle_swbp()`, `handle_singlestep()`, `uprobe_notify_resume()`.
- Uretprobe state: `struct return_instance`, `hprobe_*` state machine, `prepare_uretprobe()`, `uprobe_handle_trampoline()`, `ri_timer()`.

Dependencies/integration:
- Heavily tied to MM internals: VMAs, folios, GUP, MMU notifiers, THP collapse, page tables, `mm_flags_*`.
- Uses arch hooks for instruction analysis, trap encoding, single-step preparation/cleanup, trampoline handling, and XOL copying.
- Hooks into task lifecycle via `utask`, fork/dup paths (`uprobe_copy_process`, `uprobe_dup_mmap`), and die notifier registration in `uprobes_init()`.

Risks:
- Concurrency and lifetime management are exceptionally complex: probes are protected by a mix of refcounting, RCU tasks trace, SRCU, rwsems, seqcount, and mm locks.
- `uprobe_write()` intentionally mutates anonymous COW-broken user pages under page-table lock after MMU notifier invalidation; this is correctness-sensitive and MM-dependent.
- Return-probe handling must survive fork, longjmp/tail-call-like stack changes, and consumer removal races; the `hprobe` leased/stable/gone state machine exists to prevent UAF.
- Delayed reference-counter updates mean correctness can depend on later `mmap` activity for SDT-style reference counters.

Study notes:
- Conceptually split the file into four subsystems: registration tree, breakpoint page patching, XOL/singlestep runtime, and uretprobe return-stack tracking.
- The registration fast lookup path is `find_active_uprobe_speculative()` plus seqcount validation; this is a lockless optimization over the RB tree and current mm state.
- Many helpers are `__weak`, signaling arch override points rather than optional behavior within this file.
