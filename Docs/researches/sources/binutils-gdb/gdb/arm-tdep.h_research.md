# Research: sources/binutils-gdb/gdb/arm-tdep.h

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/arm-tdep.h`
- Purpose: central ARM target-dependent interface and shared state for GDB ARM backends. It defines ABI/FP model enums, the `arm_gdbarch_tdep` payload stored in `gdbarch`, displaced-stepping state, and exported ARM helpers used by OSABI-specific files.
- Important symbols: `arm_float_model`, `arm_abi_kind`, `struct_return`, `arm_gdbarch_tdep`, `arm_displaced_step_copy_insn_closure`, `pc_write_style`, and entry points like `arm_process_displaced_insn`, `arm_software_single_step`, `arm_skip_stub`, `arm_read_description`, `arm_read_mprofile_description`.
- Configuration/state: `arm_gdbarch_tdep` carries register-layout capabilities and pseudo-register ranges for FPA/WMMX/VFP/NEON/MVE/PACBTI, M-profile stack pointer register numbers, breakpoint encodings and sizes, jump-buffer layout, ABI return convention, and optional syscall recording hook.
- Dependencies: pulls in `gdbarch.h`, `arch/arm.h`, `infrun.h`, and relies on GDB core types like `regcache`, `frame_info_ptr`, `target_desc`, `type`, and displaced stepping base classes.
- Integration role: this header is the contract between generic ARM support and OS/ABI-specific setup code such as WinCE/BSD variants; `arm-wince-tdep.c` mutates the `arm_gdbarch_tdep` fields defined here.
- Risks/study notes: many fields are capability toggles plus base/count pairs, so consistency matters when pseudo-register sets are synthesized. The displaced-stepping closure is union-heavy and instruction-form-specific, so callers must initialize only the matching branch. Comments note enum/string table coupling (`fp_model_strings` in `arm-tdep.c`), so enum edits have external synchronization requirements.
