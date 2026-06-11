# Research: sources/binutils-gdb/gdbserver/linux-arm-low.cc

Source group: `group-000406-3b6524db9c52`
Grouped report: `Docs/researches/groups/group-000406-3b6524db9c52_research.md`

## `sources/binutils-gdb/gdbserver/linux-arm-low.cc`
- Purpose: ARM/Linux `gdbserver` low-level target implementation. It binds `linux_process_target` hooks for PC access, software breakpoint encoding, syscall trap decoding, next-PC calculation, register-set selection, and ARM hardware breakpoint/watchpoint management.
- Important symbols/configuration: `arm_target`; `arm_linux_hwbp_cap` populated via `PTRACE_GETHBPREGS`; fixed per-process/per-thread mirrors in `arch_process_info` and `arch_lwp_info`; `MAX_BPTS`/`MAX_WPTS` capped at 32; `arm_regmap` and `arm_regsets` define legacy ptrace register access; HWCAP feature bits drive target-description selection.
- Dependencies: heavy use of `linux-low.h`, ARM helpers from `arch/arm*.h`, AArch32/Linux target-description helpers, ptrace requests (`PTRACE_GET/SETVFPREGS`, `PTRACE_GET/SETHBPREGS`, `PTRACE_GETREGSET`), and memory/register helpers like `collect_register`, `supply_register`, `target_read_memory`.
- Integration role: this is the architecture bridge between generic `gdbserver` process/thread control and ARM kernel ABI details. It decides whether to use `regs_info_aarch32` or legacy `regs_info_arm`, chooses the correct tdesc from detected FP/NEON/IWMMXT features, and defers actual debug-register writes until `low_prepare_to_resume`.
- Risks: hardware watchpoints are constrained to power-of-two lengths and to one hardware window; unsupported shapes fail with `-2`. Capability counts above 32 trigger `internal_error`. Watchpoint detection depends on Linux `SIGTRAP`/`TRAP_HWBKPT` conventions and `si_errno` sign. The code assumes specific kernel ptrace behavior around VFP support and old-vs-new fork inheritance of debug registers.
- Study notes: focus on `arm_linux_hw_point_initialize`, `low_prepare_to_resume`, `arm_read_description`, and `get_next_pcs_syscall_next_pc`. Those four areas explain most ABI-sensitive behavior: encoding hardware debug control words, deferred register programming, feature-driven tdesc selection, and ARM/OABI/EABI syscall stepping including `sigreturn`.
