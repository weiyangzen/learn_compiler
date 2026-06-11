## `sources/binutils-gdb/sim/frv/decode.c`

Machine-generated FR-V simulator decoder for `frvbf`. This chunk shows the front half of the decode pipeline: it builds runtime instruction descriptors, classifies raw instruction words into `FRVBF_INSN_*` enums, and extracts operand fields into `ARGBUF` layouts for downstream semantic handlers.

Purpose:
- `frvbf_insn_sem[]` is the master compile-time map from semantic opcode (`FRV_INSN_*` / virtual op) to decoder enum (`FRVBF_INSN_*`) and semantic format (`FRVBF_SFMT_*`).
- `frvbf_insn_data[FRVBF_INSN__MAX]` is the runtime `IDESC` table used by the simulator after initialization.
- `frvbf_decode(...)` is the hot-path decoder: it uses bit slicing and masks over `base_insn` / `entire_insn`, picks an instruction type, then jumps to an `extract_sfmt_*` block that fills `abuf->fields.*`.

Important symbols/configuration:
- `WANT_CPU frvbf` / `WANT_CPU_FRVBF` select the CGEN-generated CPU variant.
- `init_idesc()` binds each `IDESC` to `CGEN_INSN` metadata, instruction attributes, length, and optionally model timing under `WITH_PROFILE_MODEL_P`.
- `frvbf_init_idesc_table()` first seeds every slot with `frvbf_insn_sem_invalid`, then overlays valid entries from `frvbf_insn_sem[]`, and stores the table in `CPU_IDESC(cpu)`.
- The decoder relies heavily on CGEN macros and types: `CGEN_CPU_INSN_TABLE`, `CGEN_INSN_ATTRS`, `CGEN_INSN_BITSIZE`, `EXTRACT_LSB0_UINT/SINT`, `CGEN_TRACE_EXTRACT`, `PROFILE_MODEL_P`.

Dependencies and integration role:
- Includes `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`; this is tightly coupled to the GNU sim/CGEN infrastructure rather than standalone logic.
- Integration path is: raw fetched instruction -> `frvbf_decode` -> `IDESC` + populated `ARGBUF` -> semantic executor/profile model elsewhere.
- Virtual instructions (`VIRTUAL_INSN_X_*`) are treated like normal decode targets via `cgen_virtual_insn_table`, so the simulator can inject pre/post/chain pseudo-ops into the same dispatch machinery.

Visible decode structure:
- Primary dispatch uses the top-level opcode field `((insn >> 18) & 127)`, then refines with secondary fields and exact-mask checks.
- Many opcodes share extractor formats, e.g. arithmetic ops reuse `extract_sfmt_add`, condition-code variants reuse `extract_sfmt_addcc`, and many load/store families differ only by enum target.
- Extract blocks both store semantic inputs and, when profiling is enabled, annotate explicit input/output register roles such as `out_GRdoublek`, `out_FRdoublek`, `out_ICCi_1`.

Risks:
- This is generated code; manual edits are likely to be overwritten and are hard to review safely.
- Correctness depends on tight alignment among `FRVBF_INSN_*` enum values, `frvbf_insn_sem[]`, `frvbf_insn_data[]`, and the `ARGBUF` union layouts.
- The goto-and-label style is efficient but brittle for human maintenance; a wrong `#define FLD(...)` target or reused field layout can silently corrupt extracted operands.
- There is an explicit “magic number” note in `init_idesc()` for instruction length derivation, indicating generated but non-self-describing logic.
- This chunk ends mid-extractor (`extract_sfmt_stbi`), so the full set of extractors and any trailing helpers are not visible here.

Study notes:
- Read this as CGEN output, not hand-written architecture design. The key abstractions are `IDESC`, `insn_sem`, `FRVBF_SFMT_*`, and `ARGBUF`.
- For architecture understanding, the most useful patterns are opcode-mask groups and shared `sfmt` extractor reuse.
- If tracing behavior, start with `frvbf_decode()` case selection, then follow the matching `extract_sfmt_*` label, then inspect the semantic function bound through the corresponding `IDESC`.
