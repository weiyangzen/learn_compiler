# Research: sources/binutils-gdb/gdb/aarch64-nat.h

Source group: `group-000273-6b469ffa4839`
Grouped report: `Docs/researches/groups/group-000273-6b469ffa4839_research.md`

## `sources/binutils-gdb/gdb/aarch64-nat.h`
Purpose: public/native interface for AArch64 hardware breakpoint/watchpoint support plus a target mixin.

Important symbols/configuration:
- Declares process-state accessors and hardware breakpoint/watchpoint helpers.
- `template <typename BaseTarget> struct aarch64_nat_target` overrides target methods:
  - `can_use_hw_breakpoint`
  - `region_ok_for_hw_watchpoint`
  - `insert_watchpoint` / `remove_watchpoint`
  - `insert_hw_breakpoint` / `remove_hw_breakpoint`

Dependencies:
- Includes `breakpoint.h`, `nat/aarch64-hw-point.h`, and `target.h`.

Integration role:
- Lets a native target inherit `aarch64_nat_target<BaseTarget>` and automatically gain common AArch64 watchpoint/breakpoint behavior.

Risks:
- The mixin covers insertion/removal but not every possible debug-stop hook; users still need the rest of the native target plumbing.
- ABI/API coupling to `nat/aarch64-hw-point.h` is tight.

Study notes:
- This header is the reuse mechanism; `aarch64-nat.c` is the shared implementation behind it.
