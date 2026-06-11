# Research: sources/binutils-gdb/gdbserver/linux-loongarch-low.cc

Source group: `group-000406-3b6524db9c52`
Grouped report: `Docs/researches/groups/group-000406-3b6524db9c52_research.md`

## `sources/binutils-gdb/gdbserver/linux-loongarch-low.cc`
- Purpose: LoongArch/Linux `gdbserver` low-level target with regset support plus deferred hardware breakpoint/watchpoint handling.
- Important symbols/configuration: `loongarch_target`; `arch_process_info` contains `loongarch_debug_reg_state`; regset helpers for GPR/FPR/LSX/LASX/LBT state; breakpoint encoding `05 00 2a 00` with fixed length 4; optional regsets keyed by `NT_LARCH_LSX`, `NT_LARCH_LASX`, and `NT_LARCH_LBT`.
- Dependencies: `linux-low.h`, `tdesc.h`, `arch/loongarch.h`, ELF/common constants, and native helpers from `nat/loongarch-*.h` for debug-register capacity, state mutation, and per-thread resume handling.
- Integration role: combines generic Linux process control with LoongArch-specific regset layouts and native debug-register logic. Insert/remove operations update the mirrored `debug_reg_state`; actual kernel programming happens later in `low_prepare_to_resume` via `loongarch_linux_prepare_to_resume`.
- Risks: `low_cannot_fetch_register` and `low_cannot_store_register` are intentionally unimplemented and will assert if the framework uses the wrong path. Watchpoint stop detection relies on both `PTRACE_GETSIGINFO` and a secondary address match against mirrored state. `low_new_fork` blindly copies the parent debug-register mirror, assuming later cleanup will normalize kernel state.
- Study notes: concentrate on the regset packing helpers and the deferred debug-register workflow (`low_insert_point`/`low_remove_point`/`low_prepare_to_resume`). This file’s core pattern is “mirror state in process memory, then synchronize on resume,” which matches how many Linux hw-point backends avoid immediate per-thread ptrace churn.
