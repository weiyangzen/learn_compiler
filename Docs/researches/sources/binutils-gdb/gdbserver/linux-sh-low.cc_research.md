# Research: sources/binutils-gdb/gdbserver/linux-sh-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-sh-low.cc`
- Purpose: Small SuperH Linux backend for `gdbserver`, providing target-description setup, general-register fill support, software breakpoints, and PC access.
- Important symbols/config:
  - `sh_target` implements only essential hooks.
  - `sh_regmap` maps 41 SH registers to ptrace/general-register buffer offsets; `MQ` is explicitly omitted and one slot is `-1`.
  - `sh_breakpoint = 0xc3c3` is the 16-bit trap pattern.
  - Single regset entry provides only a fill function for general regs.
- Dependencies/integration:
  - Uses `linux-low.h`, optional `<sys/reg.h>`, `<asm/ptrace.h>`, and auto-generated `tdesc_sh`.
- Integration role:
  - Simple `current_process()->tdesc = tdesc_sh` backend with no optional regset probing, no watchpoints, and no tracepoints.
  - `initialize_low_arch` just initializes the tdesc and regset metadata.
- Risks/study notes:
  - Regset support is asymmetric here: only fill is defined, no store callback.
  - Good baseline for comparison with larger backends: fixed tdesc, fixed-width regs, minimal architecture-specific policy.
