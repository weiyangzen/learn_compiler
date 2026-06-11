# Research: sources/binutils-gdb/sim/cris/decodev10.c

Source group: `group-000605-e5e9c27ec780`
Grouped report: `Docs/researches/groups/group-000605-e5e9c27ec780_research.md`

## `sources/binutils-gdb/sim/cris/decodev10.c`
Machine-generated CRIS v10 simulator decoder for the `crisv10f` CPU variant. Its job is to map a fetched instruction word plus any extension words into an `IDESC` entry and populate `ARGBUF` fields for later semantic execution; it does not implement instruction behavior itself.

Important symbols:
- `crisv10f_insn_data[CRISV10F_INSN__MAX]`: static runtime-populated descriptor table, later attached to `CPU_IDESC(cpu)`.
- `crisv10f_insn_sem[]` and `crisv10f_insn_sem_invalid`: compile-time mapping from logical instruction type to semantic format and descriptor index.
- `init_idesc()`: fills `IDESC` from CGEN metadata (`CGEN_CPU_INSN_TABLE`, `CGEN_INSN_ATTRS`, `CGEN_INSN_BITSIZE`), and optionally wires profiling timing via `MODEL_TIMING`.
- `crisv10f_init_idesc_table()`: zeroes the table, seeds all entries as invalid, then overwrites valid instruction slots from `crisv10f_insn_sem`.
- `crisv10f_decode()`: large decision tree over instruction bitfields that selects `CRISV10F_INSN_*`, then jumps to an `extract_sfmt_*` block to decode operands/immediates into `abuf->fields`.

Dependencies and integration:
- Depends on simulator/CGEN infrastructure from `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`.
- Uses CGEN helpers/macros heavily: `EXTRACT_LSB0_UINT/SINT`, `GETIMEMUSI`, `CGEN_TRACE_EXTRACT`, `PROFILE_MODEL_P`, `GET_H_V32_NON_V32`, `GET_H_INSN_PREFIXED_P`.
- Reads extension words directly from instruction memory (`pc + 2`) for constant/PC-relative formats such as `movec*`, `cmpc*`, `jump_c`, `bdap_32_pc`.
- Integration boundary is tight with the semantic layer: many different opcodes share one `sfmt_*` extraction layout, so semantic handlers must interpret those shared fields correctly.

Risks:
- This file is generated; manual edits are brittle and will be overwritten.
- Decoder correctness depends on enum/index alignment with generated headers and semantic tables.
- Many instructions alias the same extract format (`ADD`/`SUB`, signed/unsigned variants, byte/word/dword families), so subtle semantic mismatches can hide behind identical operand extraction.
- PC-relative calculations and delayed extension-word fetches depend on helper macros and architecture mode flags; width/sign-extension mistakes here would affect control flow and literal loads.
- Profiling metadata writes are interleaved into extraction blocks and assume exact field-layout compatibility in `ARGBUF`.

Study notes:
- Read this as two layers: opcode classification first, operand extraction second.
- The `goto extract_sfmt_*` structure is intentional CGEN output to avoid duplicated switch tails.
- Repeated `#define FLD(f)` remaps show which `ARGBUF` union member each semantic format uses; some formats intentionally reuse another format’s storage layout.
