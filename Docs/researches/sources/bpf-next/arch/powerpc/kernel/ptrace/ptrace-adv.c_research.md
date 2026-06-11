# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-adv.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-adv.c`
Purpose: ptrace/hwdebug backend for CPUs with PowerPC advanced debug registers (DBCR/IAC/DAC/DVC).

Important symbols/configuration: `user_enable_single_step()` / `user_enable_block_step()` manipulate `dbcr0` and `MSR_DE`; `ppc_gethwdinfo()` exposes hardware capabilities from `CONFIG_PPC_ADV_DEBUG_*`; `ptrace_set_debugreg()` emulates legacy single-DABR-style access over DAC state; `ppc_set_hwdebug()` and helpers manage instruction and data breakpoints, including range/mask modes when configured.

Dependencies/integration: wired into generic ptrace entry points in `ptrace.c`; depends on debug register layout in `thread_struct`, `struct ppc_hw_breakpoint`, and macros like `DBCR_ACTIVE_EVENTS`, `dbcr_iac_range()`, and `dbcr_dac()`.

Risks: slot allocation and range pairing rules are subtle; several paths assume `child->thread.regs` is valid when updating `MSR_DE`; hardware capability macros heavily change semantics; the legacy debugreg ABI only exposes a reduced view.

Study notes: distinguish three APIs: legacy `PTRACE_{GET,SET}_DEBUGREG`, modern `PPC_PTRACE_*HWDEBUG`, and internal single-step controls.
