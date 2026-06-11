# Research: sources/binutils-gdb/gdb/loongarch-tdep.h

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/loongarch-tdep.h`

- Purpose: shared LoongArch target-dependent declarations between base and Linux-specific implementations.
- Important symbols:
  - Extern `regset` declarations for general, FP, LSX, LASX, and LBT register note handlers.
  - `struct loongarch_gdbarch_tdep`, extending `gdbarch_tdep_base` with:
    - `abi_features`
    - `loongarch_syscall_record` callback
    - `syscall_next_pc` callback
  - `loongarch_process_record` declaration.
- Dependencies: includes `gdbarch.h`, LoongArch architectural constants/types, ELF/opcode headers, and `regset.h`.
- Integration role: defines the minimal private ABI between `loongarch-tdep.c` and `loongarch-linux-tdep.c`; Linux code fills callback pointers, base ISA code consumes them.
- Risks: the tdep callback interface is small but critical; null or mismatched callback setup would affect syscall stepping and process record.
- Study notes: use this header as the index for cross-file coupling. The `tdep` struct shows exactly which behaviors the Linux layer overrides.
