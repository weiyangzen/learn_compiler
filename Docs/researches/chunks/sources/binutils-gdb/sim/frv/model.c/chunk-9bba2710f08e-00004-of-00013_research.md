## `sources/binutils-gdb/sim/frv/model.c`

Partial-view notes for the FR-V simulator’s instruction timing/resource model wrappers.

**Purpose**
This chunk is a large dispatch layer of `static int model_*` functions. Each wrapper decodes operand references from `ARGBUF`, builds a compact `referenced` bitmask, then delegates to a lower-level unit model such as `frvbf_model_fr500_u_integer(...)` or `frvbf_model_fr550_u_media_4(...)`. The return value is accumulated cycle cost. The visible code is about per-instruction modeling, not instruction semantics.

**Important symbols / configuration**
- `SIM_CPU *current_cpu`, `IDESC *idesc`, `ARGBUF *abuf`: core simulator/model inputs passed into every wrapper.
- `SEM_ARGBUF((SEM_ARG) sem_arg)`: converts semantic-execution argument storage into the decoded argument buffer used by the model.
- `#define FLD(f) abuf->fields.<format>.f`: per-function macro selecting the decoded field layout for that instruction format.
- `abuf->written` copied into `insn_referenced`: drives conditional dependency tracking. Many wrappers translate source bit positions into compact `referenced` positions before calling the helper.
- Operand locals are initialized to `-1`, then only populated if the helper needs them. This is a visible convention across the file.
- Families visible here:
  - `model_fr550_*`: media / accumulator / pack-unpack instructions.
  - `model_fr500_*`: integer ALU, divide/multiply, loads/stores, swaps, GR<->FR/SR moves, and branch forms.

**Dependencies**
Visible helpers define the real pipeline/resource behavior:
- FR550: `frvbf_model_fr550_u_media`, `_media_3_dual`, `_media_3_acc`, `_media_3_wtacc`, `_media_3_mclracc`, `_media_4`, `_media_4_quad`, `_media_dual_expand`, `_media_quad`, `_exec`.
- FR500: `frvbf_model_fr500_u_integer`, `_idiv`, `_imul`, `_exec`, `_set_hilo`, `_gr_load`, `_fr_load`, `_gr_store`, `_fr_store`, `_swap`, `_gr2fr`, `_fr2gr`, `_gr2spr`, `_spr2gr`, `_branch`.
- Decoding depends on many `abuf->fields.sfmt_*` layouts such as `sfmt_addcc`, `sfmt_cswap`, `sfmt_cldbfu`, `sfmt_fcbeqlr`, etc. The wrappers are tightly coupled to those decode schemas.

**Integration role**
This code sits between decode/semantic argument preparation and the actual microarchitectural timing helpers. Its job is instruction-specific adaptation:
- choose the right decode format,
- extract only the relevant operands,
- map `abuf->written` bits to the helper’s compact dependency mask,
- select the correct execution unit helper.

The repeated naming patterns suggest this file is effectively a generated or generator-shaped instruction-to-model binding table.

**Patterns and study notes**
- Plain FR500 ALU ops like `add/sub/and/or/xor/sll/srl/sra/scan` all funnel into `frvbf_model_fr500_u_integer(...)` with nearly identical operand handling.
- Divide and multiply wrappers differ mainly by helper selection: `_idiv` vs `_imul`.
- Immediate forms (`*i`, `*icc`, `*dfi`, etc.) usually omit `in_GRj` population and only mark the actually used register/output bits.
- Conditional forms (`c*`, `bc*`, `fcb*`, `cld*`, `cst*`) do not blindly mark all operands; they translate `abuf->written` bit positions into `referenced`.
- Loads/stores are strongly normalized:
  - GR loads: `_u_gr_load`
  - FR loads: `_u_fr_load`
  - GR stores: `_u_gr_store`
  - FR stores: `_u_fr_store`
- Branch wrappers distinguish ICC-based vs FCC-based conditions by whether they populate `in_ICCi_2` or `in_FCCi_2`, then use `_u_branch`.
- Several wrappers are effectively placeholders in this chunk, calling `_u_exec` without extracting operands (`mnop`, `mcop1`, some `ldc/stc`, `movgfq/movfgq`, etc.).
- FR550 media wrappers show the same structure but with accumulator/packed-register specific operands like `ACC40Sk`, `FRintieven`, `FRintkeven`.

**Risks**
- The code is highly repetitive; copy/paste drift is the main maintenance risk. Small bit-index mistakes in `insn_referenced` mapping would silently distort hazard modeling.
- Some wrappers leave inputs at `-1` and still call nontrivial helpers. That is probably intentional for unused operands, but it makes correctness dependent on helper-side conventions.
- Conditional variants use different source bit numbers for similar-looking instructions (`1<<4`, `1<<5`, `1<<6`, etc.); these are easy to misread during edits.
- Because this is only a partial chunk, correctness of dispatch registration or helper implementations cannot be verified here.

**What to study next**
- Compare a few wrapper families side by side: `add/addcc/addi/addicc/cadd/caddcc` and `ld/ldi/cld/nld` to understand the decode-format and dependency-bit conventions.
- Trace one helper contract, especially `frvbf_model_fr500_u_integer(...)` or `_u_branch(...)`, to learn what each `referenced` bit position means.
- Check whether this file is generated; the repetition strongly suggests a generator or machine description upstream.
