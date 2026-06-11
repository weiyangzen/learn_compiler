# Research: sources/binutils-gdb/gdbserver/win32-aarch64-low.cc

Source group: `group-000411-e6835de04767`
Grouped report: `Docs/researches/groups/group-000411-e6835de04767_research.md`

## `sources/binutils-gdb/gdbserver/win32-aarch64-low.cc`
Purpose: Windows AArch64 low-level target backend for `gdbserver`, covering register mapping, thread context management, PC/single-step handling, and hardware breakpoint/watchpoint integration.

Important symbols/configuration:
- Global backend state:
  - `aarch64_debug_reg_state debug_reg_state`
  - process-global `aarch64_tdesc`
- `aarch64_notify_debug_reg_change` marks all process threads dirty so debug registers are refreshed on resume.
- `aarch64_insert_point` / `aarch64_remove_point` map generic breakpoint types to AArch64 hw debug register operations.
- `aarch64_get_thread_context` requests `full | floating | debug | extended` Windows context flags.
- `aarch64_prepare_to_resume` copies mirrored breakpoint/watchpoint registers into `CONTEXT::{Bvr,Bcr,Wvr,Wcr}`.
- `aarch64_mappings[]` maps GDB register numbers to `CONTEXT` offsets.
- `aarch64_arch_setup` queries registry value `"CP 4028"` to infer `ID_AA64DFR0_EL1` hardware breakpoint count, clamps to `ARM64_MAX_BREAKPOINTS`, and hardcodes watchpoints to `1`.

Dependencies:
- `win32-low.h` backend interface, Windows `CONTEXT`, `GetThreadContext`.
- AArch64 helpers from `arch/aarch64.h`, `nat/aarch64-hw-point.h`, `tdesc.h`.

Integration role:
- Fills `win32_target_ops the_low_target`, making this the architecture-specific plug-in used by generic Win32 server code.
- Supplies target description and expedited registers (`x29`, `sp`, `pc`) for remote register packets.

Risks:
- Uses global `debug_reg_state`/`aarch64_tdesc`, explicitly relying on Windows port limitations: no bi-arch, no multi-process.
- Registry-derived hw-breakpoint count can diverge from actual runtime capability.
- Comment says “thumb instruction” in AArch64 path when handling `len == 3`; likely copied wording, so treat that branch as compatibility logic rather than architecture terminology.
- `aarch64_stopped_by_watchpoint` depends on Win32 exception metadata shape (`ExceptionCode`, `NumberParameters`).

Study notes:
- Compare this with other `win32-*-low.cc` files to understand the common `win32_target_ops` contract.
- `prepare_to_resume` is deferred-update design: state changes only mark threads dirty until resume time.
