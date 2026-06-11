# Research: sources/bpf-next/arch/arm64/kernel/debug-monitors.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/debug-monitors.c`
Purpose: implements arm64 self-hosted debug monitor control, single-step support, and BRK/BKPT exception dispatch.

Important symbols/configuration:
- Architecture/version probe: `debug_monitors_arch()` reads sanitized `ID_AA64DFR0_EL1.DebugVer`.
- MDSCR control: `mdscr_read()`, `mdscr_write()`, per-CPU `mde_ref_count`/`kde_ref_count`, `enable_debug_monitors()`, `disable_debug_monitors()`.
- Init hooks: debugfs `debug_enabled`, early param `nodebugmon`, CPU hotplug `clear_os_lock()`.
- Exception handlers: `do_el0_softstep()`, `do_el1_softstep()`, `do_el0_brk64()`, `do_el1_brk64()`, `try_handle_aarch32_break()`.
- User/kernel stepping API: `user_*single_step()`, `kernel_*single_step()`.

Dependencies:
- Consumes sanitized feature registers from `cpufeature.c`.
- Integrates with ptrace, uprobes, kprobes, kretprobes, KGDB, KASAN, UBSAN, CFI, and generic trap delivery.
- Used by the EL0/EL1 exception paths in `entry-common.c`.

Integration role:
- Dispatch point for software breakpoints and single-step state transitions once low-level exception entry has decoded ESR.

Risks:
- Refcounted enable/disable paths rely on non-preemptible context.
- `disable_debug_monitors()` builds a bitmask by complementing bits; easy to misread, though intentional.
- Userspace AArch32 breakpoint decoding uses `get_user()` from faulting PC and only handles architected breakpoint encodings.

Study notes:
- `call_el1_break_hook()` is the key kernel BRK multiplexer.
- Step-state helpers manipulate saved SPSR.SS rather than only live hardware state.
