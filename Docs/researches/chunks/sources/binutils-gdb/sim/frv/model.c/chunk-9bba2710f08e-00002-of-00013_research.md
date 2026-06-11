## `sources/binutils-gdb/sim/frv/model.c`

This chunk is the simulator timing/model layer for FR-V/FR550 instructions. Each `model_*` function receives a decoded semantic argument buffer (`ARGBUF` via `SEM_ARGBUF`), extracts operand fields from a specific `sfmt_*` layout, computes which operands/resources are actually referenced, and delegates to a lower-level timing helper such as `frvbf_model_fr550_u_integer`, `..._u_gr_load`, `..._u_branch`, or the generic `..._u_exec`. The return value is the modeled cycle count for that instruction instance.

Important visible symbols and structure:
- `SIM_CPU *current_cpu`, `IDESC *idesc`, `ARGBUF *abuf`: core simulator state, instruction descriptor, and decoded operand bundle.
- `#define FLD(f) abuf->fields.sfmt_*.f`: per-function alias selecting the right decode layout.
- `int referenced` plus `int UNUSED insn_referenced = abuf->written`: bitmasks controlling which logical operands/results are live for hazard/timing purposes.
- FR-V multimedia/DSP-style handlers (`model_frv_*`) in this chunk are mostly thin wrappers over `frvbf_model_frv_u_exec(...)` with no operand-level specialization.
- FR550 handlers are much richer and split by execution unit:
  - integer ALU: `frvbf_model_fr550_u_integer`
  - integer divide/multiply: `..._u_idiv`, `..._u_imul`
  - loads/stores: `..._u_gr_load`, `..._u_fr_load`, `..._u_gr_store`, `..._u_fr_store`
  - branch/control flow: `..._u_branch`
  - register moves/conversions: `..._u_gr2fr`, `..._u_fr2gr`, `..._u_gr2spr`, `..._u_spr2gr`
  - swaps and hi/lo setup: `..._u_swap`, `..._u_set_hilo`

Dependencies visible in the chunk:
- Decode-format structs such as `sfmt_addcc`, `sfmt_cswap`, `sfmt_cldbfu`, `sfmt_beq`, `sfmt_fbne`, `sfmt_stdfi`, etc. The model code is tightly coupled to the decoder’s ABI.
- Operand naming conventions (`in_GRi`, `out_GRk`, `out_FRdoublek`, `in_ICCi_2`, `out_spr`) imply strong dependence on the FR-V register-file model and condition-code representation.
- `abuf->written` bit positions are part of the contract between decode/semantic generation and this timing model.

Integration role:
- This file sits between instruction decode/semantic expansion and the simulator’s pipeline/resource model.
- The large family of `model_fr550_*` functions gives per-instruction resource usage, letting the simulator distinguish plain ALU ops, multiplies/divides, GR/FR loads and stores, conditional forms, and branch forms.
- Conditional and “nullified” variants (`c*`, `n*`, `cld*`, `nld*`, etc.) reuse the same unit helpers but gate `referenced` bits off `abuf->written`, so timing depends on whether sources/destinations are considered active.

Notable patterns in this chunk:
- Massive boilerplate strongly suggests generated code rather than hand-written per-instruction modeling.
- Many FR-V multimedia instructions (`model_frv_mand`, `model_frv_mqmulhs`, `model_frv_mnop`, etc.) do not extract operands beyond choosing the right `sfmt_*`; they just call generic `..._u_exec`.
- FR550 scalar instructions usually do explicit operand extraction and mark referenced inputs/outputs before dispatch.
- Conditional forms often translate `insn_referenced` bits into a new `referenced` mask instead of unconditionally marking operands. The exact bit numbers differ by format, e.g. `cswap`-based ops use one mapping, `caddcc` another, and load/store formats yet others.
- Branch families are highly regular:
  - integer branches consume `in_ICCi_2`
  - floating branches consume `in_FCCi_2`
  - link-register/control forms mostly differ only in which branch-related reference bits are marked

Risks and maintenance concerns:
- The code is extremely brittle to decode-layout drift. If any `sfmt_*` field ordering or `abuf->written` bit semantics change, the timing model can silently become wrong.
- Bitmask mappings are easy to get wrong because similar-looking instruction families use different source/destination bit positions.
- Generic `..._u_exec` use for many FR-V DSP instructions means the model may under-specify hazards/latency compared with the more detailed FR550 paths.
- Because many functions are nearly identical, review-by-inspection is poor; errors will hide in the few changed field names or bit indices.
- The chunk ends mid-function (`model_fr550_bnvlr`), so branch-family completeness cannot be assessed from the visible slice alone.

Study notes:
- Read this file as a generated dispatch table of micro-model adapters, not as algorithmic logic.
- To understand any one instruction, trace three things only: chosen `sfmt_*`, which operands are copied into locals, and which unit helper is called.
- The most valuable comparison pairs in this chunk are:
  - plain vs conditional ops (`add` vs `cadd`, `swap` vs `cswap`)
  - normal vs nullified loads/stores (`ld*` vs `nld*`)
  - GR vs FR memory ops (`..._u_gr_load/store` vs `..._u_fr_load/store`)
  - integer vs floating branches (`beq` family vs `fbeq` family)
- If auditing correctness, prioritize `insn_referenced`/`referenced` translations and the destination slot used for double-width results (`out_GRdoublek`, `out_FRdoublek`).
