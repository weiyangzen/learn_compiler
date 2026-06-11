# Research: sources/binutils-gdb/sim/ppc/cpu.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/cpu.h`
Public CPU interface and contract for the implementation above. It exposes creation/init, PC/state control, time/decrementer APIs, optional idecode cache access, VM/TLB exposure for debugger-like privileged access, interrupt/reservation/register access, and context-sync macros such as `IS_PROBLEM_STATE`, `IS_64BIT_MODE`, and `IS_FP_AVAILABLE`. Dependencies are broad: registers, device/core/vm/events/interrupts/psim/model/monitor/os-emulation headers. Study notes: PC is intentionally kept outside the register file for performance/ABI reasons; `cpu_restart`/`cpu_halt`/`cpu_error` are marked noreturn; `memory_reservation` models lwarx/stwcx-style state.
