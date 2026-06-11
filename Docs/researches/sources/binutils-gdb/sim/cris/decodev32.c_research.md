# Research: sources/binutils-gdb/sim/cris/decodev32.c

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/decodev32.c`
- Purpose: machine-generated CRIS v32 instruction decoder for the GNU simulator. It builds per-instruction descriptor metadata, classifies a 16-bit base instruction into a `CRISV32F_INSN_TYPE`, then extracts operand fields into `ARGBUF` for semantic handlers and profiling.
- Important symbols: `crisv32f_insn_data` is the static `IDESC` table; `crisv32f_insn_sem[]` maps instruction kinds to semantic formats; `init_idesc` fills runtime descriptor fields from CGEN tables; `crisv32f_init_idesc_table` installs the descriptor table into the CPU; `crisv32f_decode` is the main opcode-switch decoder.
- Decoding structure: the top-level switch keys heavily on `((insn >> 4) & 0xff)` and sometimes secondary slices such as bits 12..15 or low nibble. Some opcodes are disambiguated by exact masks against `base_insn` or extension words. Each successful branch jumps to an `extract_sfmt_*` block that populates the matching `abuf->fields.*` layout.
- Dependencies: `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`, CGEN descriptor accessors such as `CGEN_CPU_INSN_TABLE`, `CGEN_INSN_ATTRS`, `EXTRACT_LSB0_*`, `GETIMEMUSI`, tracing macros, and optional profiling via `WITH_PROFILE_MODEL_P`.
- Integration role: this is the front end between instruction fetch and semantic execution. The generated main loop and semantic switch code depend on the decoder having chosen the right `IDESC`, extracted the right fields, and recorded profile-model inputs/outputs in the expected `ARGBUF` union members.
- Risks: correctness is highly coupled to generator output and union layout aliases like `#define FLD(f) abuf->fields.sfmt_addc_m.f`; a wrong shared format or stale generated file would silently misroute operands. Multiword instructions depend on `GETIMEMUSI(pc + 2)` and PC-relative computations, so endianness/offset mistakes would be hard to diagnose.
- Study notes: focus first on `crisv32f_decode`, then inspect a few representative extractors: register-register (`extract_sfmt_add_d_r`), memory/register (`extract_sfmt_add_m_b_m`), constant-extension (`extract_sfmt_movecdr`), and branch/PC-relative (`extract_sfmt_bcc_b`, `extract_sfmt_lapc_d`). The profiling writes in each extractor are useful for understanding operand roles.
