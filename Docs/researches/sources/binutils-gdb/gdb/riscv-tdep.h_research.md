# Research: sources/binutils-gdb/gdb/riscv-tdep.h

Source group: `group-000349-e24019222531`
Grouped report: `Docs/researches/groups/group-000349-e24019222531_research.md`

## `sources/binutils-gdb/gdb/riscv-tdep.h`
Purpose: public RISC-V GDB target header defining register numbering, DWARF mappings, per-architecture state, and exported helpers used by other RISC-V support code.

Important symbols/configuration:
- Register-number enums define the cooked numbering contract for integer, FP, CSR, privilege, and vector registers. CSR numbering is generated from `opcode/riscv-opc.h`, keeping GDB aligned with opcode/CSR tables.
- DWARF register constants establish translation ranges for GPRs, FPRs, vectors, and CSRs.
- `riscv_gdbarch_tdep` stores architecture-defining feature sets (`isa_features`, `abi_features`), cached FP union type, pseudo/duplicate CSR bookkeeping, unknown CSR block tracking, and optional syscall stepping/record hooks.
- Exported APIs: `riscv_isa_xlen`, `riscv_isa_flen`, `riscv_abi_xlen`, `riscv_abi_flen`, `riscv_abi_embedded`, `riscv_software_single_step`, `riscv_supply_regset`, `riscv_process_record`, and `riscv_feature_name_csr`.

Dependencies:
- Pulls in `arch/riscv.h` for `riscv_gdbarch_features` and shared architectural definitions, plus `gdbarch.h` for the tdep base and core types.

Integration role:
- Serves as the interface boundary between `riscv-tdep.c` and other RISC-V files. The enum layout is especially important because the `.c` implementation assumes stable ranges for group membership, pseudo-register placement, DWARF mapping, and CSR alias math.

Risks:
- Register numbering is sparse and semantically overloaded; downstream code depends on exact ranges like `RISCV_FIRST_CSR_REGNUM`, `RISCV_PRIV_REGNUM`, and `RISCV_V0_REGNUM`.
- The comment notes RV128 as a theoretical case in API docs, but visible implementation in `riscv-tdep.c` mostly reasons in 4/8-byte paths; this is a study point for future completeness.
- Default sentinel values (`-2`, `-1`) in `riscv_gdbarch_tdep` are deliberate and misuse-prone if future code forgets the distinction.

Study notes:
- Use this file as the map for all magic register constants seen in `riscv-tdep.c`.
- The `riscv_gdbarch_tdep` fields explain several “why is this stored here?” decisions in the implementation, especially pseudo `fflags`/`frm` and duplicate CSR suppression.
