# Research: sources/binutils-gdb/gdb/nat/aarch64-hw-point.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-hw-point.h`
- Purpose: shared definitions for AArch64 hardware breakpoint/watchpoint support.
- Important symbols/config: max counts/alignment constants, debug-architecture constants, `DR_CONTROL_*` bitfield macros, and `struct aarch64_debug_reg_state`.
- Dependencies/integration: included by generic and Linux-native implementations; exposes the callback `aarch64_notify_debug_reg_change` that the OS backend must implement.
- Risks/study notes: `AARCH64_HBP_MAX_NUM`/`AARCH64_HWP_MAX_NUM` must not exceed the bit width of `dr_changed_t` used by Linux per-thread dirty tracking. Control register bitfield macros are ABI-sensitive and assumed by encode/decode logic.
