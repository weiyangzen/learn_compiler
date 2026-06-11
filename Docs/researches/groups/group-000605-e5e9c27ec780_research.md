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

## `sources/binutils-gdb/sim/cris/decodev10.h`
Generated public decode interface for the same `crisv10f` target. It declares the decoder/init entry points, the instruction and semantic-format enums that index generated tables, and external model/profiling hooks used by the simulator backend.

Important symbols/configuration:
- Entry points: `crisv10f_decode`, `crisv10f_init_idesc_table`, `crisv10f_sem_init_idesc_table`, `crisv10f_semf_init_idesc_table`.
- `CRISV10F_INSN_TYPE`: exhaustive enum of decoded instructions, including virtual instructions (`X_INVALID`, `X_AFTER`, `X_BEFORE`, chaining markers) and ending with `CRISV10F_INSN__MAX` for table sizing.
- `CRISV10F_SFMT_TYPE`: enum of semantic field layouts used by decode/extract code.
- Model hooks: `crisv10f_model_crisv10_u_*` function-unit handlers and `crisv10f_model_insn_before/after` profiling callbacks.

Dependencies and integration:
- Relies on externally defined simulator types like `SIM_CPU`, `IDESC`, `IADDR`, `CGEN_INSN_WORD`, and `ARGBUF`.
- Enum values are not just labels; `decodev10.c` indexes arrays with them, so order is part of the generated ABI between decode, semantics, and profiling code.
- The declared `sem_init`/`semf_init` functions indicate separate initialization of semantic function pointers beyond base descriptor setup.

Risks:
- Reordering or hand-editing enums would break descriptor-table indexing and semantic dispatch.
- External hook prototypes must remain signature-compatible with generated callers.
- Because this is generated, downstream code should treat it as a synchronized artifact with `decodev10.c`, not an independently maintainable interface.

Study notes:
- `CRISV10F_INSN__MAX` is the authoritative size constant for descriptor tables.
- The distinction between instruction enums and semantic-format enums matters: many instructions map to the same `SFMT`, which explains the heavy extractor reuse in the C file.
- The virtual instruction entries are simulator plumbing, not ISA opcodes, but they participate in the same descriptor/index scheme.
