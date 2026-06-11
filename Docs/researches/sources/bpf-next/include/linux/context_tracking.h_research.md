# Research: sources/bpf-next/include/linux/context_tracking.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/context_tracking.h`
Purpose: public helpers for entering/exiting user, guest, exception, and idle-related context-tracking states.

- Important symbols: `user_enter/exit`, `user_enter_irqoff`/`user_exit_irqoff`, `exception_enter/exit`, `context_tracking_guest_enter/exit`, `ct_idle_enter/exit`, RCU watching helpers, `CT_WARN_ON`.
- Configuration: split across `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_USER_FORCE`, and `CONFIG_CONTEXT_TRACKING_IDLE`, with no-op fallbacks when disabled.
- Dependencies: scheduler, vtime, context-tracking state definitions, instrumentation header, `asm/ptrace.h`.
- Integration role: architecture entry/exit code and idle/user transition code use these wrappers rather than manipulating raw state directly.
- Risks: many functions assume interrupts-disabled or specific context. Incorrect use can desynchronize context tracking from RCU watching state.
- Study notes: the public wrappers mostly guard calls with `context_tracking_enabled()`; the real machinery is in the lower-level `__ct_*` functions and the state header.
