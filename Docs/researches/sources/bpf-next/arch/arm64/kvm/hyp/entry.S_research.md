# Research: sources/bpf-next/arch/arm64/kvm/hyp/entry.S

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/entry.S`
- Purpose: low-level guest entry/exit world-switch assembly for shared hyp code.
- Important symbols/config:
  `__guest_enter`, `__guest_exit`, `__guest_exit_panic`, `__guest_exit_restore_elr_and_panic`.
  Switches callee-saved regs, `sp_el0`, MTE state, pointer-auth keys, guest GPRs, and handles post-exit pending SError.
- Dependencies/integration:
  pairs with higher-level exit handling in `hyp/include/hyp/switch.h` and host-side run loop.
  uses macros from `fpsimdmacros`, KVM asm helpers, MTE and ptrauth support.
- Risks:
  sequencing is critical: once guest regs are restored, comments explicitly forbid touching registers before `eret`.
  exit path contains a narrow asynchronous-abort window; extable fixups are used to recover/report correctly.
- Study notes:
  best read as two symmetric halves: save hyp/restore guest on entry, then save guest/restore hyp on exit.
