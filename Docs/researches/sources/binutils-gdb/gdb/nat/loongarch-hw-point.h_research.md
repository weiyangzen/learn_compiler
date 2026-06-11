# Research: sources/binutils-gdb/gdb/nat/loongarch-hw-point.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/loongarch-hw-point.h`
- Purpose: declares LoongArch hardware breakpoint/watchpoint limits, state structures, control macros, and helper APIs.
- Important symbols/configuration: max slot counts (`LOONGARCH_HBP_MAX_NUM`, `LOONGARCH_HWP_MAX_NUM`), `LOONGARCH_HWP_MAX_LEN_PER_REG`, `CTRL_PLV3_ENABLE`, `DR_CONTROL_ENABLED`, and `struct loongarch_debug_reg_state`.
- Dependencies/integration: consumed by both generic LoongArch watchpoint bookkeeping and Linux ptrace-backed update code.
- Risks/study notes: slot maxima are compile-time limits that must not exceed the bit width of the change bitmap type used by the Linux layer.
