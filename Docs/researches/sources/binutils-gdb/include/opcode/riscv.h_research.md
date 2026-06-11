# Research: sources/binutils-gdb/include/opcode/riscv.h

Source group: `group-000488-f032af1246e3`
Grouped report: `Docs/researches/groups/group-000488-f032af1246e3_research.md`

## `sources/binutils-gdb/include/opcode/riscv.h`
Purpose: higher-level RISC-V encoding/decoding support layer on top of `riscv-opc.h`. It defines the canonical instruction word type (`typedef uint64_t insn_t`), bitfield helpers, immediate extract/encode macros, instruction constructors, operand metadata, and the public opcode table structures used by assembler/disassembler code.

Important symbols/configuration: `riscv_insn_length()` is the main length classifier for 16/32/48/64 and some longer encodings; it hardcodes `RISCV_MAX_INSN_LEN 22` but returns `2` for unsupported longer forms. The `EXTRACT_*` / `ENCODE_*` macro families cover base, compressed, vector, Zc, CORE-V, and MIPS-custom immediates. `RISCV_RTYPE`/`ITYPE`/`STYPE`/`BTYPE`/`UTYPE`/`JTYPE` build instruction words from `MATCH_*` bases. Field-shift/mask definitions (`OP_SH_*`, `OP_MASK_*`) centralize decode layout. `enum riscv_insn_class` is the main legality taxonomy for ISA subsets and vendor extensions. `struct riscv_opcode` is the core descriptor used by opcode tables, pairing mnemonic, ISA class, operand syntax, match/mask, matcher callback, and flags.

Dependencies/integration role: this header depends directly on [`riscv-opc.h`](sources/binutils-gdb/include/opcode/riscv-opc.h), and on `<stdint.h>` / `<stdlib.h>`. It exposes `extern` opcode/register-name tables and `riscv_get_sp_base()`, so it is a shared ABI-like interface between opcode data and the code that assembles/disassembles instructions. Some macros also depend on types not declared here, notably `offsetT` in `VALIDATE_S_IMM`, so inclusion order matters for some users.

Risks: this file is macro-dense and assumes arguments are sane; many helpers evaluate inputs in bitwise contexts without runtime checks. `riscv_insn_length()` deliberately punts unsupported very-long encodings by returning `2`, which is a visible fallback hazard if future encodings appear. The encode/validate scheme is compact but brittle: a wrong immediate macro can still compile and emit a semantically wrong instruction. The ISA-class enum is also a long, manually synchronized compatibility matrix, so table/class drift is a real risk.

Study notes: the most important mental model is layered use. `riscv-opc.h` supplies opcode constants; this file supplies bit manipulation, legality classes, and the `riscv_opcode` schema. For understanding assembly syntax handling, focus on `struct riscv_opcode`, `enum riscv_insn_class`, and the `EXTRACT_`/`ENCODE_` pairs. For instruction emission bugs, compare `VALID_*` macros with the corresponding `RISCV_*TYPE` constructors and field masks.
