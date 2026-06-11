# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/debug-sr.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/debug-sr.h`
- Purpose: debug-register save/restore helpers shared in hyp code.
- Important symbols/config:
  macros `save_debug`, `restore_debug`; owner selector `__vcpu_debug_regs()`; switch helpers `__debug_switch_to_guest_common()`, `__debug_switch_to_host_common()`.
- Dependencies/integration:
  manipulates breakpoint/watchpoint registers plus `MDCCINT_EL1`; chooses guest vs host-owned debug state depending on `vcpu->arch.debug_owner`.
- Risks:
  register-count-dependent fallthrough macros are fragile but efficient; wrong `brps/wrps` handling would leak debug config across host/guest.
- Study notes:
  concrete buffer/tracing side effects live in `nvhe/debug-sr.c`; this header covers core register swapping.
