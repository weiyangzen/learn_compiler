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
