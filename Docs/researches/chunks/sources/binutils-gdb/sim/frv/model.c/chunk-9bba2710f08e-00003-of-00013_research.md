## `sources/binutils-gdb/sim/frv/model.c` (chunk `chunk-9bba2710f08e-00003-of-00013`)

**Purpose**
This chunk is a large bank of FR550-specific instruction timing/model wrappers. Each `model_fr550_*` function translates decoded operand fields from `ARGBUF` into a normalized call to a lower-level unit model such as `frvbf_model_fr550_u_branch`, `_u_trap`, `_u_float_arith`, or `_u_media_*`, then returns accumulated `cycles`.

**Important symbols and structure**
- `ARGBUF`, `IDESC`, `SEM_ARGBUF`, `SEM_ARG`: decode/semantic plumbing passed into every model stub.
- `FLD(f)`: per-function macro selecting the active decode format, e.g. `sfmt_fcbeqlr`, `sfmt_teq`, `sfmt_cfmadds`.
- `abuf->written` copied into `insn_referenced`: drives conditional dependency bits.
- `referenced`: bitmask describing which operands/results are relevant to the unit model for hazard/timing purposes.
- Common stub shape:
  - initialize operand slots to `-1`
  - pull only relevant fields with `FLD(...)`
  - set `referenced` bits, sometimes gated by `insn_referenced`
  - dispatch to a unit model
- Visible unit-model families:
  - control flow: `_u_branch`
  - generic execution: `_u_exec`
  - traps/checks: `_u_trap`, `_u_check`
  - cache/TLB ops: `_u_ici`, `_u_dci`, `_u_dcf`, `_u_icpl`, `_u_dcpl`, `_u_icul`, `_u_dcul`
  - register/commit ops: `_u_clrgr`, `_u_clrfr`, `_u_commit`
  - FP ops: `_u_float_convert`, `_u_fr2fr`, `_u_float_arith`, `_u_float_div`, `_u_float_sqrt`, `_u_float_compare`, `_u_float_dual_compare`
  - media/SIMD/ACC ops: `_u_media_set`, `_u_media`, `_u_media_quad`, `_u_media_3_*`, `_u_media_4*`

**Dependencies and integration role**
- Depends on earlier declarations/types/macros not shown here: operand formats (`sfmt_*`), register-like types (`INT`), and the `frvbf_model_fr550_u_*` helpers.
- Integrates decode-layer data with the FR550 pipeline/resource model. These wrappers appear to be the per-opcode boundary between instruction semantics/decoding and the cycle/hazard engine.
- Operand format names encode ABI-relevant operand layouts; correctness here depends on matching the right `sfmt_*` variant to the opcode.

**Behavioral patterns visible in this chunk**
- Branch families (`b*lr`, `fb*lr`, `cb*`, `fcb*`, `jmp*`, `call*`) mostly differ only in whether they source `ICCi`, `FCCi`, GR operands, and whether link/output state contributes to `referenced`.
- Trap/check families (`t*`, `ft*`, `ti*`, `fti*`, `ck*`, `fck*`, `cck*`, `cfck*`) are similarly template-driven, with condition-register selection deciding whether `ICCi` or `FCCi` is passed.
- Many privileged/system/cache/TLB ops are modeled as plain `_u_exec` with no explicit operands in this chunk, suggesting fixed-latency or opaque handling at this layer.
- Several double/dual/quad FP/media instructions are either fully modeled through specialized helpers or reduced to `_u_exec`, so fidelity varies by opcode family.

**Risks**
- Extremely repetitive code makes copy/paste drift likely:
  - wrong `sfmt_*` selector
  - wrong `insn_referenced` bit index
  - wrong `referenced` bit position
  - wrong helper family (`_u_media` vs `_u_media_quad`, etc.)
- `referenced` bit semantics are implicit in this chunk; if producer/consumer meaning changes elsewhere, many stubs must stay synchronized.
- Initializing unused operands to `-1` is safe only if all callees reliably ignore unreferenced operands.
- Some conditionally-modeled variants use `insn_referenced` while near-identical neighbors set bits unconditionally; that asymmetry deserves validation when debugging timing mismatches.

**Study notes**
- Read this file as generated/template-style code, not hand-crafted opcode logic.
- The fastest way to understand a function is:
  1. identify the `sfmt_*`
  2. see which operands are extracted
  3. inspect `referenced` bit construction
  4. map to the chosen `_u_*` helper
- For deeper research, group stubs by helper family rather than by opcode name; that reveals the actual resource-model taxonomy much faster than scanning thousands of wrappers.

