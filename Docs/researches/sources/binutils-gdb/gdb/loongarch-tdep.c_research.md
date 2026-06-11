# Research: sources/binutils-gdb/gdb/loongarch-tdep.c

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/loongarch-tdep.c`

- Purpose: core LoongArch target-dependent implementation for GDB: instruction decoding, prologue analysis, frame unwinding, software single-step, calling convention, return-value ABI, target-description validation, register grouping, and instruction/process recording.
- Important symbols:
  - Frame handling: `loongarch_frame_cache`, `loongarch_scan_prologue`, `loongarch_frame_unwind`, `loongarch_frame_base`.
  - Single-step / control flow: `loongarch_next_pc`, `loongarch_deal_with_atomic_sequence`, `loongarch_software_single_step`; explicitly avoids placing breakpoints inside LL/SC sequences.
  - Calling convention: `loongarch_push_dummy_call`, plus helpers `pass_in_gar`, `pass_in_far`, `pass_on_stack`, `compute_struct_member`, `struct_member_info`.
  - Return ABI: `loongarch_return_value`.
  - Architecture bootstrap: `loongarch_features_from_bfd`, `loongarch_find_default_target_description`, `loongarch_gdbarch_init`.
  - Process record: `loongarch_process_record` and the many per-instruction recording helpers (`*_store_insn`, `*_atomic_access_insn`, `*_syscall_insn`, etc.).
- Dependencies: uses LoongArch opcode/decoder helpers from `arch/loongarch-insn.h` and `opcode/loongarch.h`, GDB frame/prologue/value/record subsystems, and Linux-specific syscall recording callback supplied via `loongarch_gdbarch_tdep`.
- Integration role:
  - Builds the base `gdbarch` for `bfd_arch_loongarch`.
  - Validates target descriptions for base/FPU/LSX/LASX/LBT features and allocates register numbers accordingly.
  - Exposes hooks later specialized by `loongarch-linux-tdep.c` through `gdbarch_init_osabi`.
- Risks:
  - ABI passing/return logic is dense and branch-heavy, especially for structs/complex/varargs/long double; subtle mismatches here would affect inferior calls and expression evaluation.
  - Prologue analysis recognizes a narrow set of patterns; unusual compiler output may degrade unwinding.
  - Process record support is instruction-class based and partial; unsupported instructions surface as runtime record failures.
  - Some helpers assume all LoongArch code is little-endian and instruction lengths/encodings are stable.
- Study notes:
  - The file has three large themes: unwinding, ABI marshaling, and process record. Reading in that order is easier than top-to-bottom.
  - `loongarch_gdbarch_init` is the central map of what GDB considers mandatory LoongArch architectural features.
