# Research: sources/binutils-gdb/gdb/csky-tdep.h

Source group: `group-000294-fb11f7054b9a`
Grouped report: `Docs/researches/groups/group-000294-fb11f7054b9a_research.md`

## `sources/binutils-gdb/gdb/csky-tdep.h`
Purpose: CSKY target header exporting per-arch state, register numbers, signal-frame constants, and a large set of instruction-decoding macros used by the backend.

Important symbols/configuration:
- `struct csky_gdbarch_tdep`: stores FPU ABI, hard-float flag, VDSP version, and pseudo-register capabilities.
- `enum csky_regnum`: canonical register numbers, including sparse/high-numbered special regs like `CSKY_FR16_REGNUM = 1172`.
- `enum lr_type_t`, `enum csky_insn_size_t`.
- Tdesc validation constants: `CSKY_TDESC_REGS_*`, `CSKY_FULL16_ONEHOT_VALUE`.
- ISA decode macros for stores/loads/push/pop/frame setup/branches/control-register access, used heavily by `csky_analyze_prologue`.
- Linux signal/trampoline constants such as `CSKY_SIGINFO_OFFSET`, `CSKY_MOVI_R7_173`, `CSKY_MOVI_R7_139`.

Dependencies/integration:
- Shared by both `csky-tdep.c` and `csky-linux-tdep.c`.
- Encodes ABI, instruction, and kernel-layout knowledge inline as macros rather than tables or helper functions.

Risks:
- Very macro-dense; correctness depends on bitmask definitions matching the ISA exactly.
- Sparse register numbering plus `CSKY_MAX_REGS`/`CSKY_NUM_REGS` shortcuts create room for off-by-one or tdesc mismatches.
- Signal and long-branch constants are raw magic values with little abstraction.

Study notes:
- Treat this as the decode vocabulary for the `.c` files.
- The prologue-analysis macros around `SUBI`, `PUSH`, `MOV_FP_SP`, and `R4` adjusters are the most important subset.
