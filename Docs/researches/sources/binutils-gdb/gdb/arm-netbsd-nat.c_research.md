# Research: sources/binutils-gdb/gdb/arm-netbsd-nat.c

Source group: `group-000282-a4e713f0b7c3`
Grouped report: `Docs/researches/groups/group-000282-a4e713f0b7c3_research.md`

## `sources/binutils-gdb/gdb/arm-netbsd-nat.c`
Purpose: native `gdb` target backend for debugging live NetBSD/ARM inferiors via `ptrace`, covering general registers, VFP/NEON state, and target-description selection.

Important symbols/configuration:
- `arm_netbsd_nat_target : nbsd_nat_target` overrides `fetch_registers`, `store_registers`, and `read_description`.
- `arm_supply_vfpregset`, `fetch_register`, `fetch_fp_register`, `fetch_fp_regs`, `store_register`, `store_regs`, `store_fp_register`, `store_fp_regs` implement register transfer logic.
- `read_description()` probes `machdep.fpu_present` and `machdep.neon_present` with `sysctlbyname` and selects `arm_read_description(...)` or `aarch32_read_description(false)`.
- Registration is through `INIT_GDB_FILE (arm_netbsd_nat)` and `add_inf_child_target`.

Dependencies:
- NetBSD kernel/user ABI headers: `<sys/ptrace.h>`, `<machine/reg.h>`, `<machine/frame.h>`.
- ARM target internals: `arm-tdep.h`, `arm-netbsd-tdep.h`, `aarch32-tdep.h`.
- GDB runtime objects: `regcache`, `gdbarch`, `target_desc`, `nbsd_nat_target`.

Integration role:
- This is the live-process half of NetBSD ARM support; it relies on `arm_nbsd_supply_gregset` from `arm-netbsd-tdep.c` to decode kernel `struct reg`.
- It bridges OS register layouts into GDB’s logical register numbers and decides whether the runtime register file includes VFP or NEON.

Risks:
- General-register dispatch uses `if (regno < ARM_F0_REGNUM || regno > ARM_FPS_REGNUM)` to distinguish FP registers; this assumes old ARM FP register-number ranges align with VFP handling, which is easy to get wrong if numbering changes.
- VFP loops use `<= tdep->vfp_register_count`; correctness depends on that field being a highest index rather than a count.
- `store_regs` writes a fully assembled `struct reg` without a preceding `PT_GETREGS`, so any kernel fields outside the populated members would be lost if the struct ever grows.
- Error messages are slightly inconsistent (`fetch_fp_regs` warns about “general registers”).

Study notes:
- The APCS-26/APCS-32 split is still handled explicitly for `PC`/`PS`; watch the `gdbarch_addr_bits_remove` masking logic.
- `lwp` is passed as the fourth `ptrace` argument, so per-thread register access is expected.
