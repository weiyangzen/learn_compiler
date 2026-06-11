# Research: sources/binutils-gdb/include/opcode/riscv-opc.h

Source group: `group-000488-f032af1246e3`
Grouped report: `Docs/researches/groups/group-000488-f032af1246e3_research.md`

## `sources/binutils-gdb/include/opcode/riscv-opc.h`
Purpose: central RISC-V opcode/CSR catalog shared by GDB, GAS, and binutils. It defines raw `MATCH_*` / `MASK_*` constants for instruction decoding, `CSR_*` numeric addresses, and then reuses the same data through `DECLARE_INSN`, `DECLARE_CSR`, and `DECLARE_CSR_ALIAS` expansion blocks.

Important symbols/configuration: the file is effectively an X-macro database. Standard ISA coverage is broad (`I/M/A/F/D/Q/C/V`, crypto, cache-block ops, hypervisor, Zc families, BF16, etc.), and it also includes many vendor/private spaces (CORE-V `CV_*`, T-Head `TH_*`, SiFive `SF_*`, Ventana `VT_*`, MIPS custom encodings). CSR declarations carry extra metadata via classes like `CSR_CLASS_*` and privilege-spec tags like `PRIV_SPEC_CLASS_*`, so this header is not just numeric definitions; it also encodes feature gating/versioning inputs for consumers.

Dependencies/integration role: by itself it is a macro-only definition file guarded by `RISCV_ENCODING_H`; the lower sections assume external definitions of `DECLARE_INSN`, `DECLARE_CSR`, `DECLARE_CSR_ALIAS`, `CSR_CLASS_*`, and `PRIV_SPEC_CLASS_*`. `riscv.h` includes it directly and builds higher-level helpers on top. Downstream assemblers/disassemblers can match instructions with `(word & MASK) == MATCH`, while CSR tables can be built from the declaration blocks.

Risks: maintenance risk is high because the file is enormous and repetitive, with many aliases and near-duplicates (`SCALL`/`ECALL`, `SBREAK`/`EBREAK`, RV32-special variants, vendor overlaps). Small transcription mistakes would silently corrupt decode behavior. There are visible signs of fragility: mixed naming conventions in declaration identifiers, duplicated/overlapping opcode families, and at least one suspicious repeated macro region in the CORE-V SIMD mask list. Consumers also need to know that some entries are “only used by gdb for now,” so table completeness is consumer-specific.

Study notes: read this as data, not logic. Useful slices are: base ISA opcodes first, then compressed/vector/crypto/vendor blocks, then CSR numeric space, then the `DECLARE_*` sections that expose the same catalog as typed tables. If you are tracing a decoder bug, search by mnemonic and inspect all related aliases plus any `_RV32` variant.
