# Research: sources/binutils-gdb/include/opcode/csky.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/csky.h`
- Purpose: feature-bit definitions and arch/ABI helpers for C-SKY assembler/disassembler support, plus the public disassembler entrypoint.
- Important symbols: ISA bits `CSKYV1_ISA_*`, `CSKYV2_ISA_*`, feature bits like `CSKY_ISA_TRUST`, `CSKY_ISA_MAC_DSP`, float/VDSP bits, architecture/ABI encodings `CSKY_ABI_V1`, `CSKY_ARCH_803`, helper predicates `IS_CSKY_V1`, `IS_CSKY_ARCH_810`, and `print_insn_csky`.
- Dependencies/configuration: includes `dis-asm.h` because it exposes `print_insn_csky(bfd_vma, struct disassemble_info *)`. Feature masks use `uint64_t` but this header does not include `<stdint.h>` here, so another header must provide it before inclusion.
- Integration role: one compact place to classify CPUs/ABIs and optional extensions so the decoder/assembler can gate instructions and interpret ELF flags consistently.
- Risks: ABI bits, arch ID bits, and capability flags all share the same integer space but mean different things. Callers must mask correctly with `CSKY_ARCH_MASK`/`CSKY_ABI_MASK`. Lack of local `<stdint.h>` include is an inclusion-order hazard.
- Study notes: the header is intentionally thin. The main thing to extract is the encoding of “architecture identity” versus “feature capability,” because both will likely appear in opcode-table predicates elsewhere.
