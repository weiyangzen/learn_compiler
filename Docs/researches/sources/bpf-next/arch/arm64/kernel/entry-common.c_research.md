# Research: sources/bpf-next/arch/arm64/kernel/entry-common.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/entry-common.c`
Purpose: C half of arm64 exception handling after low-level assembly saves registers. It manages irq/context tracking, user/kernel mode transitions, and ESR-based dispatch for EL0/EL1 sync/IRQ/FIQ/error paths.

Important symbols/configuration:
- Entry/exit state helpers: `arm64_enter_from_kernel_mode()`, `arm64_exit_to_kernel_mode()`, `arm64_enter_from_user_mode()`, `arm64_exit_to_user_mode()`.
- Debug/NMI helpers: `arm64_enter_el1_dbg()`, `arm64_exit_el1_dbg()`, `debug_exception_enter/exit()`.
- EL1 dispatchers: `el1h_64_sync_handler()`, `el1h_64_irq_handler()`, `el1h_64_fiq_handler()`, `el1h_64_error_handler()`.
- EL0 dispatchers: `el0t_64_sync_handler()` and compat `el0t_32_sync_handler()`.
- Syscall/FPSIMD boundary logic: `fpsimd_syscall_enter()`, `fpsimd_syscall_exit()`.
- Special handling: Cortex-A76 erratum 1463225 workaround, SDEI event entry.

Dependencies:
- Consumes low-level register frames from `entry.S`.
- Calls into many subsystem handlers: abort/undef/syscall/debug/FPSIMD/SVE/SME/BTI/GCS/MOPS/SDEI.
- Uses cpufeature-driven hooks like `system_supports_sve/sme`, speculative hardening, MTE, PAN.

Integration role:
- Main policy dispatcher between raw exception class (`ESR_ELx_EC`) and subsystem-specific handler functions, while preserving entry/exit invariants.

Risks:
- `noinstr` constraints are strict; regular instrumented code is unsafe before state helpers finish.
- Ordering matters around DAIF restore, preemption, debug entry, and user-mode exit prep.
- Syscall entry/exit has subtle SME/SVE lazy-state rules via `fpsimd_last_state.to_save`.

Study notes:
- Read alongside `entry.S`: assembly gets to `*_handler()`, this file classifies ESR and invokes real handlers.
- EL0 and EL1 flows deliberately differ for lockdep/RCU/debug semantics.
