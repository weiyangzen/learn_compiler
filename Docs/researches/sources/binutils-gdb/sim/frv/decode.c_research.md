# Research: sources/binutils-gdb/sim/frv/decode.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/frv/decode.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/decode.c/chunk-f72dff9ec79f-00001-of-00002_research.md` |
| 2 | 262144-442310 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/decode.c/chunk-f72dff9ec79f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f72dff9ec79f-00001-of-00002`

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

### Chunk 2: `chunk-f72dff9ec79f-00002-of-00002`

## `sources/binutils-gdb/sim/frv/decode.c`

This chunk is the FR-V simulator’s instruction-field extraction layer for many `sfmt_*` decode formats. Each `extract_sfmt_*` block pulls bitfields from a 32-bit `entire_insn`, writes normalized values into `abuf->fields.<format>`, emits a `CGEN_TRACE_EXTRACT(...)` trace, and returns an `IDESC` from `frvbf_insn_data[itype]`. The code is highly repetitive and looks generator-produced rather than hand-written.

Important symbols and patterns visible here:
- `EXTRACT_LSB0_UINT` / `EXTRACT_LSB0_SINT`: primary bitfield decoders; signed extraction matters for immediates like `f_d12`, `f_s5`, `f_s6`, and branch offsets.
- `FLD(f)`: per-block macro aliasing into the active decoded-field struct, e.g. `abuf->fields.sfmt_cswap.f`.
- `CGEN_TRACE_EXTRACT(...)`: standardized decode tracing hook.
- `WITH_PROFILE_MODEL_P` / `PROFILE_MODEL_P(current_cpu)`: optional profiling path that records operand usage and output/register side effects.
- Common live inputs: `current_cpu`, `pc`, `itype`, `entire_insn`, `abuf`, `frvbf_insn_data`.

Dependencies and integration role:
- This code depends on predeclared decode metadata (`IDESC`, `frvbf_insn_data`), the argument buffer layout (`abuf->fields.*`), and CGEN helper macros/types.
- It is the bridge between raw instruction bits and later semantic execution: downstream handlers consume `abuf->fields.*`, not raw instruction words.
- The profiling path also feeds a performance/modeling subsystem with operand read/write metadata, including synthetic neighboring-register accesses such as `...index_of__INT_FRk_1`.

Instruction families visible in this chunk:
- Memory/register transfer: `st*`, `swap`, `movgf/movfg`, `movgs/movsg`.
- Control flow: `bra/beq/fbra/fbne`, LR-based branches, `jmpl/calll/jmpil/call`, `rett/rei`, trap/test forms.
- Condition/control-register ops: `andcr/notcr`, `ck*`, `fck*`.
- FP scalar ops and conversions: `fitos/fstoi/fitod/fdtoi`, `fmov*`, `fadd*`, `fcmp*`, `fmadd*`, conditional `cf*` variants.
- Media/DSP-style FR/ACC ops: `mcut*`, `maddaccs`, `mmach*`, `mqmach*`, `pack/unpack`, byte/halfword shuffles, accumulator reads/writes.

Notable derived-field handling:
- Branch targets are materialized as PC-relative byte addresses, e.g. `label16 = signext(bits) * 4 + pc`.
- Split fields are reassembled, e.g. `f_spr = (f_spr_h << 6) | f_spr_l`, `f_u12 = (f_u12_h * 64) | f_u12_l`.
- Profiling records widened register footprints for double/quad or paired-register operations by writing extra synthetic fields like `...FRk_1`, `...GRj_3`, or accumulator lane indices.

Risks and study notes:
- The main risk is structural mismatch: each block must use the correct `abuf->fields.sfmt_*` view and profiling aliases. In generator-heavy code, a wrong struct target or wrong `in_/out_` annotation would silently corrupt execution or performance modeling.
- Signed-immediate math is easy to get wrong; branch and packed-immediate formats deserve close verification.
- Conditional and multi-register forms are especially dense; study the naming convention: `c` prefixes usually add `CCi/cond`, `d/q` forms imply multi-register width, and profiling metadata reveals intended operand width even when semantics are not shown here.
- Because this is only the extraction chunk, the actual behavior of each opcode is elsewhere; here, the safest reading is “decode schema + profiling metadata,” not full instruction semantics.
