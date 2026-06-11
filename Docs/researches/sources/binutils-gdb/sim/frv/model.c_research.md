# Research: sources/binutils-gdb/sim/frv/model.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/frv/model.c`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00012-of-00013_research.md` |
| 13 | 3145728-3309280 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/model.c/chunk-9bba2710f08e-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9bba2710f08e-00001-of-00013`

## `sources/binutils-gdb/sim/frv/model.c`

Partial view only. This chunk is a machine-generated FR-V simulator profiling/model file guarded by `#if WITH_PROFILE_MODEL_P`. Its visible role is to provide one per-instruction model hook, almost all of which translate a decoded instruction into a cycle estimate by calling the common backend `frvbf_model_frv_u_exec(current_cpu, idesc, 0, referenced)`.

Important symbols and configuration:
- `WANT_CPU frvbf` / `WANT_CPU_FRVBF` select the FR-V BF simulator target before including `sim-main.h`.
- Every handler has signature `static int model_frv_* (SIM_CPU *current_cpu, void *sem_arg)`.
- Common decode/plumbing types and macros are `SIM_CPU`, `ARGBUF`, `IDESC`, `SEM_ARGBUF`, `SEM_ARG`, and `UNUSED`.
- Each function defines `FLD(f)` against one `abuf->fields.sfmt_*` layout, e.g. `sfmt_addcc`, `sfmt_cswap`, `sfmt_cfmadds`, `sfmt_fcbeqlr`. In this chunk those macros are not otherwise used; they primarily bind the handler to the expected decode format.
- `abuf->written` is copied into local `insn_referenced`, but in the visible code it is unused except to suppress warnings.

Dependencies and integration role:
- Depends on `sim-main.h` for simulator core types/macros and on CGEN-generated decode structures embedded in `ARGBUF`.
- Depends heavily on the shared modeling routine `frvbf_model_frv_u_exec`, which appears to own the real timing logic; these wrappers mostly classify the instruction and forward the `IDESC`.
- The visible handlers cover a broad cross-section of the ISA: integer ALU, shifts, multiply/divide, immediate forms, loads/stores, conditional/cancelled variants, branches/calls/jumps, traps, cache/TLB/system ops, control-register logic, and floating-point arithmetic/conversion/compare/fused ops. This suggests the file is a dispatch layer between semantic decode and the profiling model.

Risks and maintenance notes:
- Because the file is generated, manual edits are likely to be overwritten; fixes should probably happen in the generator/CGEN description, not here.
- The visible implementation is highly repetitive and thin. If timing differences are needed for specific opcodes, they are probably hidden in `frvbf_model_frv_u_exec` or generator metadata rather than in these wrappers.
- The repeated `referenced = 0` / `abuf->written` pattern hints at profiling hooks that may be incomplete or intentionally stubbed in this target; worth checking whether reference tracking is implemented elsewhere.
- Since this is only a chunk, registration tables or opcode-to-handler mapping are not visible here; study should continue where these `model_frv_*` functions are installed or invoked.

Study notes:
- Treat function names as the ISA inventory for the FR-V profiling model.
- Group handlers by `sfmt_*` decode format to understand operand families faster than reading them one by one.
- The most useful next step is to inspect `frvbf_model_frv_u_exec` and the tables that bind opcodes to these handlers, because that is where opcode-specific timing behavior is likely to live.

### Chunk 2: `chunk-9bba2710f08e-00002-of-00013`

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

### Chunk 3: `chunk-9bba2710f08e-00003-of-00013`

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

### Chunk 4: `chunk-9bba2710f08e-00004-of-00013`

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

### Chunk 5: `chunk-9bba2710f08e-00005-of-00013`

## `sources/binutils-gdb/sim/frv/model.c` (chunk `chunk-9bba2710f08e-00005-of-00013`)

This chunk is a large block of `static int model_fr500_*` timing/model handlers for FR500 instructions. Each handler unpacks operands from `ARGBUF`, computes a `referenced` bitmask, and delegates to a lower-level modeling routine such as `frvbf_model_fr500_u_branch`, `_u_trap`, `_u_check`, `_u_exec`, `_u_float_*`, or `_u_media*`, returning the cycle count for that instruction form.

Important symbols and structure:
- `FLD(f)` is redefined per handler to point at the relevant decoded instruction format, e.g. `abuf->fields.sfmt_cjmpl`, `sfmt_teq`, `sfmt_fmaddd`, `sfmt_cmqmachs`.
- Common locals are `const ARGBUF *abuf = SEM_ARGBUF((SEM_ARG) sem_arg)`, `const IDESC *idesc = abuf->idesc`, `int cycles`, and `int UNUSED insn_referenced = abuf->written`.
- Operand locals are initialized to `-1`; only fields actually used by the instruction are filled. The helper call relies on `referenced` bits to know which operands/results are semantically active.
- `abuf->written` is reused as a per-instruction dependency mask. Conditional/annulled/compare-setting forms often gate `referenced` bits with checks like `if (insn_referenced & (1 << n))`.
- Helper families visible here:
  - Control flow: `_u_branch`, `_u_trap`, `_u_check`
  - System/cache/TLB/barrier: `_u_ici`, `_u_dci`, `_u_icpl`, `_u_dcpl`, `_u_icul`, `_u_dcul`, `_u_barrier`, `_u_membar`
  - Register/control ops: `_u_clrgr`, `_u_clrfr`, `_u_commit`
  - Floating-point: `_u_float_convert`, `_u_float_dual_convert`, `_u_fr2fr`, `_u_float_arith`, `_u_float_dual_arith`, `_u_float_div`, `_u_float_sqrt`, `_u_float_compare`, `_u_float_dual_compare`
  - Media/SIMD-ish ops: `_u_media`, `_u_media_quad_arith`, `_u_media_dual_mul`, `_u_media_quad_mul`, `_u_media_quad_complex`, `_u_media_dual_expand`, `_u_media_dual_unpack`, `_u_media_dual_btoh`, `_u_media_dual_htob`

Visible instruction groups and integration role:
- Branch/call/jump forms (`jmp*`, `call*`, conditional branch variants) map decoded operands plus condition-code inputs (`ICCi`, `FCCi`) into `_u_branch`.
- Trap/check families (`t*`, `ft*`, `ck*`, `fck*`, `cck*`, `cfck*`) use integer or floating condition registers and selective reference masks, suggesting this layer models scoreboarding/dependencies as much as raw latency.
- System instructions (`ici`, `dci`, `icpl`, `dcpl`, `bar`, `membar`, TLB/cache ops) mostly either forward register operands to specialized helpers or fall back to `_u_exec` for opaque timing.
- Floating-point coverage is broad: moves, neg/abs, sqrt, add/sub/mul/div, comparisons, converts between scalar/int/double encodings, fused/dual forms, and conditional variants (`cf*`, `nf*`, `fd*`).
- Media coverage is similarly broad: bitwise ops, rotates, shifts, pack/unpack, saturating arithmetic, multiply-accumulate, accumulator reads/writes, quad-lane forms, and complex multiply-style instructions.

Dependencies visible in the code:
- Strong dependence on the decoded operand layout in `ARGBUF.fields.sfmt_*`.
- Strong dependence on helper APIs staying aligned with the `referenced` bit numbering; the wrapper logic is mostly bitmask plumbing.
- `SIM_CPU` and `IDESC` are threaded unchanged into every helper, so this layer is an instruction-specific adapter between decode and the FR500 execution/timing model.

Risks:
- The code is highly repetitive; copy/paste or generator defects would be hard to spot manually, especially around `referenced` bit positions.
- Many handlers differ only in `FLD` source and a few mask bits; a single off-by-one in `insn_referenced` tests could silently model hazards incorrectly.
- Unused operands remain `-1`; correctness depends on helpers ignoring any operand whose bit is not set in `referenced`.
- Some mnemonics route to generic `_u_exec` despite having distinct names, so real microarchitectural distinctions may be intentionally collapsed or may be under-modeled in this layer.

Study notes:
- Read these handlers by helper family rather than mnemonic-by-mnemonic; the real semantics of the model live in the `frvbf_model_fr500_u_*` functions.
- Track three things per wrapper: selected `sfmt_*`, which operand locals are populated, and which `referenced` bits are asserted conditionally vs unconditionally.
- Conditional forms (`c*`, `cf*`, `cc*`, `n*`) are mostly the same operation with dependency-mask filtering, so compare them side by side to understand the simulator’s hazard bookkeeping.

### Chunk 6: `chunk-9bba2710f08e-00006-of-00013`

## `sources/binutils-gdb/sim/frv/model.c`

**Purpose**
This chunk is the instruction-model dispatch layer for the FR-V simulator’s `tomcat` core, with a small `fr500` tail at the start. It defines a very large number of `static int model_*` functions, one per instruction mnemonic, each converting a generic semantic argument into the common simulator types and then delegating cycle computation to a core-specific executor.

**Important symbols and configuration**
- `model_tomcat_*` and `model_fr500_*`: per-instruction modeling entry points.
- `SIM_CPU *current_cpu`: simulator CPU state passed into every model routine.
- `ARGBUF`, `SEM_ARGBUF`, `SEM_ARG`: semantic/decode argument plumbing.
- `IDESC *idesc`: instruction descriptor forwarded to the executor.
- `FLD(f)`: per-function macro binding the active decoded field layout, e.g. `sfmt_addcc`, `sfmt_cswap`, `sfmt_fbne`, `sfmt_fmaddd`.
- `frvbf_model_tomcat_u_exec(...)` and `frvbf_model_fr500_u_exec(...)`: the real execution/timing backends used by almost every wrapper in this chunk.
- Local pattern repeated everywhere:
  - `int cycles = 0;`
  - `int referenced = 0;`
  - `int UNUSED insn_referenced = abuf->written;`
  - `cycles += frvbf_model_*_u_exec(current_cpu, idesc, 0, referenced);`

**Dependencies**
- Strong compile-time dependency on simulator ABI/types/macros: `SIM_CPU`, `ARGBUF`, `IDESC`, `UNUSED`, `SEM_ARGBUF`.
- Strong structural dependency on `abuf->fields.sfmt_*` union members matching each opcode’s decoded format.
- Runtime behavior depends almost entirely on `frvbf_model_tomcat_u_exec` / `frvbf_model_fr500_u_exec`; these wrappers contribute little logic of their own.

**Integration role**
- Acts as the glue between decoded instruction formats and the timing/model backend.
- Encodes opcode-to-format pairing: arithmetic, shifts, loads/stores, branches, traps, cache/TLB ops, condition-code ops, and extensive floating-point variants all select a specific `sfmt_*` layout before calling the shared executor.
- The visible design suggests an auto-generated model file: many mnemonics differ only by function name and chosen decode format, not by local logic.

**Risks**
- Extremely repetitive; manual edits are error-prone and likely should be generator-driven.
- In the visible code, `referenced` is always `0` and `insn_referenced` is unused. If dependency/resource tracking is meant to matter, it is either ignored here or handled elsewhere.
- Since nearly all mnemonics share the same `tomcat_u_exec` call shape, opcode-specific timing differences are opaque in this layer and easy to mis-assume when reading only this file.
- The `FLD` macro often selects a format that is never otherwise referenced locally, so correctness depends on external conventions rather than obvious local use.

**Study notes**
- Read this chunk as a dispatch table expressed as C functions, not as hand-written instruction logic.
- The most informative data here is:
  - which mnemonics exist,
  - which `sfmt_*` decode layout each mnemonic uses,
  - which core backend (`tomcat` vs `fr500`) they dispatch to.
- For deeper understanding, the next places to inspect would be the definitions of `frvbf_model_tomcat_u_exec`, `frvbf_model_fr500_u_exec`, and the `ARGBUF`/`sfmt_*` layouts, because this chunk mostly standardizes entry plumbing rather than implementing behavior.

### Chunk 7: `chunk-9bba2710f08e-00007-of-00013`

## `sources/binutils-gdb/sim/frv/model.c`

This chunk is a per-instruction simulator modeling layer. Each `model_*` function unwraps `sem_arg` into `ARGBUF`, selects a decoded operand layout via `FLD(f)`, computes a `referenced` bitmask, and delegates cycle/resource accounting to a lower-level `frvbf_model_*` helper, returning accumulated `cycles`.

- Purpose: the visible span covers a transition from `tomcat` handlers to `fr400` handlers. The `tomcat` block mostly treats many FP/media instructions as generic execution events, while the `fr400` block models integer ALU ops, mul/div, loads/stores, register moves, swaps, special-register moves, and branch families with explicit operand extraction.
- Important symbols: `SIM_CPU`, `ARGBUF`, `IDESC`, `SEM_ARGBUF`, `abuf->fields.sfmt_*`, `abuf->written` as `insn_referenced`, local `referenced` bitmasks, and sentinel `-1` values for unused operands/results. The `FLD` macro is rebound per function to the relevant decoded instruction format.
- Dependencies: all real timing/resource behavior lives in helpers such as `frvbf_model_tomcat_u_exec`, `frvbf_model_fr400_u_exec`, `frvbf_model_fr400_u_integer`, `_u_idiv`, `_u_imul`, `_u_gr_load`, `_u_fr_load`, `_u_gr_store`, `_u_fr_store`, `_u_swap`, `_u_gr2fr`, `_u_fr2gr`, `_u_gr2spr`, `_u_spr2gr`, `_u_set_hilo`, and `_u_branch`.
- Integration role: this file is glue between decoded instruction semantics and the simulator’s microarchitectural model ABI. It does not implement instruction semantics directly; it packages decoded operands and reference/write information into helper-call arguments.
- Operand/reference tracking: unconditional forms set fixed `referenced` bits directly. Conditional forms (`c*`, `cld*`, `cst*`, etc.) gate those bits with `insn_referenced & (1 << N)`, so the exact bit positions in `abuf->written` matter to correctness.
- Tomcat-specific note: the visible `tomcat` handlers are nearly uniform boilerplate. Distinct mnemonics (`maddhss`, `mqmachu`, `mbtohe`, `mclracc_*`, etc.) usually just bind a format struct and call `frvbf_model_tomcat_u_exec(..., referenced=0)`, so operand-level hazard detail is not expressed here.
- FR400 arithmetic note: scalar ops like `add/sub/and/or/xor`, shifts, immediates, and condition-code variants route to `frvbf_model_fr400_u_integer`; signed/unsigned divide to `_u_idiv`; multiply families to `_u_imul`; `setlo/sethi` to `_u_set_hilo`.
- FR400 memory note: the chunk systematically covers GR/FR loads and stores across byte/half/word/double/quad widths, signed/unsigned forms, update forms (`*u`), immediate forms (`*i`), conditional forms (`c*`), and many `n*` forms that bypass operand-specific modeling and fall back to `_u_exec`.
- FR400 control-flow note: integer and floating branch families (`b*`, `fb*`, `*lr`) all normalize into `frvbf_model_fr400_u_branch`, with ICC/FCC operands extracted from format-specific fields and separate reference-bit handling for branch-related side effects.
- Risks: the code is extremely repetitive, so field-selection or bitmask mistakes would be hard to spot manually. Magic `insn_referenced` bit positions are brittle. Many handlers share the same `sfmt_*` despite different mnemonics, so correctness depends heavily on those format definitions and helper contracts.
- Study notes: the next files worth checking are the definitions of `ARGBUF.fields.sfmt_*`, the meaning of `abuf->written` bit positions, and the implementations of the `frvbf_model_*` helpers. No tests, schemas, or build logic are visible in this chunk.

### Chunk 8: `chunk-9bba2710f08e-00008-of-00013`

## `sources/binutils-gdb/sim/frv/model.c` (chunk `chunk-9bba2710f08e-00008-of-00013`)

This chunk is a large dispatch layer for FR-V simulator timing/resource modeling, dominated by `static int model_fr400_*` and early `model_fr450_*` helpers. Each function decodes operands from `ARGBUF`, builds a small `referenced` bitmask, and forwards the instruction to a lower-level unit model such as `frvbf_model_fr400_u_branch`, `..._u_trap`, `..._u_check`, `..._u_exec`, `..._u_media_*`, or `frvbf_model_fr450_u_integer/idiv/imul`. The visible code looks highly mechanical and likely generated: every wrapper defines `FLD(f)` against a specific `abuf->fields.sfmt_*` view, pulls `idesc`, initializes operand locals to `-1`, extracts only the relevant fields, and returns accumulated `cycles`.

Important symbols and structure:
- Core inputs: `SIM_CPU *current_cpu`, `void *sem_arg`, `const ARGBUF *abuf`, `const IDESC *idesc`.
- Operand extraction: `FLD(...)` maps to different semantic formats like `sfmt_fcbeqlr`, `sfmt_bceqlr`, `sfmt_cjmpl`, `sfmt_teq`, `sfmt_ftne`, `sfmt_cfckne`, `sfmt_mwcut`, `sfmt_cmmachs`, etc.
- Hazard/resource bookkeeping: `referenced` bits are set either unconditionally (`referenced |= 1 << n`) or conditionally from `abuf->written` via `insn_referenced & (1 << n)`. This suggests the wrapper is encoding which architectural inputs/outputs matter for pipeline/resource accounting, not implementing instruction semantics directly.
- Unit-model families visible here:
  - Control flow: branch/jump/call via `frvbf_model_fr400_u_branch`.
  - Trap/check/system: `..._u_trap`, `..._u_check`, `..._u_exec`, `..._u_barrier`, `..._u_membar`.
  - Cache/TLB ops: `..._u_ici`, `..._u_dci`, `..._u_dcf`, `..._u_icpl`, `..._u_dcpl`, `..._u_icul`, `..._u_dcul`.
  - Floating/media/packed ops: many `..._u_media_*` variants, including accumulator (`ACC40*`/`ACCG*`) and quad/dual helpers.
  - FR450 transition: first visible FR450 integer/divide/multiply wrappers switch to `frvbf_model_fr450_u_*`.

Dependencies and integration role:
- This code sits between decoded instruction formats (`abuf->fields.sfmt_*`) and CPU-specific performance models (`fr400`, `fr450` helpers). It is likely part of the simulator’s per-instruction cycle model rather than execution semantics.
- The ABI/config dependency is mostly structural: if `ARGBUF` field layouts, `sfmt_*` variants, or helper signatures change, these wrappers must stay in lockstep.
- The chunk spans many instruction classes: conditional branches on integer and floating condition codes, traps/checks, cache/TLB/system ops, scalar FP conversions/arithmetic, and media/DSP-style FR400 instructions, then begins FR450 integer modeling.

Risks and maintenance notes:
- The main correctness risk is the encoded `referenced` bit positions and `insn_referenced` source-bit checks. These are tiny, repetitive, and easy to break silently.
- Many wrappers differ only by semantic-format selection or a single conditional bit index (`1<<5`, `1<<6`, `1<<9`, etc.); review changes with diff tools that emphasize those constants.
- Because behavior is almost entirely delegated, debugging wrong cycle counts likely requires tracing both this wrapper layer and the target `frvbf_model_*` unit helper.
- Study this chunk by grouping wrappers by helper family rather than by instruction mnemonic; the code is easier to understand as “operand/reference adapters” than as standalone instruction implementations.

### Chunk 9: `chunk-9bba2710f08e-00009-of-00013`

## `sources/binutils-gdb/sim/frv/model.c`

This chunk is a dense dispatch layer for FR450 simulator timing/resource modeling. It defines many `static int model_fr450_*` handlers, each unpacking decoded operands from `ARGBUF`, building a `referenced` bitmask, and delegating to a lower-level unit model such as `frvbf_model_fr450_u_integer`, `_u_imul`, `_u_idiv`, `_u_gr_load`, `_u_fr_load`, `_u_gr_store`, `_u_fr_store`, `_u_branch`, `_u_trap`, `_u_swap`, `_u_gr2fr`, `_u_fr2gr`, `_u_gr2spr`, `_u_spr2gr`, `_u_set_hilo`, or the generic `_u_exec`. The visible slice covers integer ALU ops, conditional/flag-setting variants, immediate forms, loads/stores to GR/FR state, register-transfer ops, branches/calls/jumps, and trap instructions.

Important symbols and structure:
- `FLD(f)` is redefined per handler to select the right decoded format struct, e.g. `sfmt_addcc`, `sfmt_cswap`, `sfmt_swapi`, `sfmt_cldbfu`, `sfmt_fcbeqlr`.
- `abuf->written` is copied into `insn_referenced` and used to decide which operands/results are actually live for conditional or partial-write instructions.
- Operand locals follow a naming convention that exposes the register file and width: `in_GRi`, `out_GRdoublek`, `out_FRintk`, `out_ICCi_1`, `in_FCCi_2`, `out_spr`.
- `referenced` is a compact dependency mask passed to the unit model; unconditional forms usually set bits directly, while conditional forms gate them on `insn_referenced`.
- Many “n*” or unimplemented-looking forms (`nld*`, `ldc`, `stc`, `movgfq`, `rett`, etc.) fall back to `frvbf_model_fr450_u_exec`, indicating a generic execution cost without richer operand/resource modeling in this slice.

Dependencies and integration role:
- These handlers sit between instruction decode (`ARGBUF`, `IDESC`, `SEM_ARGBUF`) and per-unit performance/resource models.
- The decode-format choice is tightly coupled to operand extraction; changing an `sfmt_*` layout or `written` bit numbering would require synchronized updates here.
- The helpers likely encapsulate pipeline/resource accounting, while this layer provides instruction-specific operand mapping and liveness metadata.

Risks visible in the code:
- Extremely repetitive boilerplate makes the file fragile to copy/paste mistakes; the main correctness surface is the `referenced` mask and the exact `insn_referenced` bit positions.
- Conditional families (`c*`, `*cc`, `*lr`, `fc*`) depend on magic bit numbers like `(1 << 4)`, `(1 << 6)`, `(1 << 8)` with no local explanation.
- Unused operands are left as `-1`; correctness depends on downstream helpers never consuming them unless the matching bit is set.
- Generic `_u_exec` fallback may under-model hazards or bandwidth for instructions that have real architectural side effects but no detailed model in this slice.

Study notes:
- Read this file by instruction family, not function-by-function: integer ops, load/store, branch, trap, move/convert.
- Compare unconditional and conditional variants to understand `abuf->written` semantics.
- The suffixes encode behavior: `cc` updates condition codes, `i` is immediate, `d/q` imply wider transfers, `u` appears to distinguish an addressing/variant form, `lr` ties into branch-with-link/register forms.
- The real timing behavior is not here; the most valuable follow-up is tracing the `frvbf_model_fr450_u_*` helpers that consume these masks and operands.

### Chunk 10: `chunk-9bba2710f08e-00010-of-00013`

## `sources/binutils-gdb/sim/frv/model.c` (partial chunk)

**Purpose**
This chunk is a large table of per-instruction timing/model wrappers for the FR-V simulator. Each `model_fr450_*` or `model_simple_*` function decodes operand fields from `ARGBUF`, computes a `referenced` bitmask, and forwards to a lower-level execution-cost helper such as `frvbf_model_fr450_u_exec`, `_trap`, `_check`, `_branch`, `_media_*`, or `frvbf_model_simple_u_exec`.

**Important symbols and structure**
- `SIM_CPU *current_cpu`, `SEM_ARG`, `ARGBUF`, `IDESC`: core simulator/model inputs.
- `SEM_ARGBUF ((SEM_ARG) sem_arg)`: converts semantic-execution argument to the decoded argument buffer.
- `#define FLD(f) abuf->fields.sfmt_*.f`: per-wrapper macro binding to the instruction-format struct for that opcode.
- `abuf->written` copied to `insn_referenced`: used as a bit source to decide whether specific operands/results participate in dependency accounting.
- Common local pattern:
  - initialize decoded operands to `-1`
  - fill only the fields relevant to the helper
  - set `referenced` bits conditionally or unconditionally
  - accumulate and return `cycles`

**Dependencies**
- Strongly coupled to decoded operand layouts in `abuf->fields.sfmt_*`; every wrapper assumes the right instruction-format variant.
- Strongly coupled to lower-level FR450/simple model helpers:
  - control/exception: `frvbf_model_fr450_u_exec`, `_trap`, `_check`, `_branch`
  - cache/TLB/system: `_ici`, `_dci`, `_dcf`, `_icpl`, `_dcpl`, `_icul`, `_dcul`, `_barrier`, `_membar`
  - media/FPU/accumulator paths: `_media_1` through `_media_7`, `_media_hilo`, `_media_dual_expand`, `_media_2_acc[_dual]`, `_media_4[_accg]`, etc.
  - fallback/simple core: `frvbf_model_simple_u_exec`
- The chunk visibly spans FR450-specific instructions and a separate “simple” model family.

**Integration role**
- This is the glue layer between decoded instruction semantics and architectural performance/resource modeling.
- It appears to classify instructions into modeling families:
  - traps/checks/branches
  - cache/TLB/barrier/system ops
  - floating-point and conditional floating-point ops
  - media/vector/ACC40/ACCG operations
  - simple scalar/load-store/ALU instruction model
- The `referenced` bitmask likely feeds hazard, dependency, or resource-usage accounting in the lower-level helpers.

**Risks**
- The file is highly repetitive; correctness depends on tiny differences in `sfmt_*`, selected operands, and bit positions. Manual edits are error-prone.
- `referenced` mapping is opaque and brittle. A wrong `(1 << n)` or wrong source field would silently skew cycle/dependency modeling.
- Many wrappers declare more operands than they populate; that is probably intentional, but it makes auditing harder.
- Visible oddities worth checking later, without asserting they are bugs:
  - `model_fr450_mdcutssi` uses `FLD (out_FRintkeven)` while assigning `out_FRintk`.
  - `model_fr450_mqsllhi` / `model_fr450_mqsrahi` load both `in_FRinti` and `in_FRintj` from `in_FRintieven`.
- The `model_simple_*` region mostly collapses many distinct opcodes onto `frvbf_model_simple_u_exec`, so simple-model fidelity is intentionally coarse.

**Study notes**
- Treat this as mostly generated dispatch code, not hand-crafted algorithmic logic.
- To understand an opcode, read four things together:
  - its `sfmt_*` operand layout
  - which `FLD(...)` members are extracted
  - how `referenced` bits are set from `abuf->written`
  - which `frvbf_model_*` helper family it calls
- The FR450 section is more semantically specialized; the `simple` section is largely uniform and useful as a contrast in model granularity.

### Chunk 11: `chunk-9bba2710f08e-00011-of-00013`

## `sources/binutils-gdb/sim/frv/model.c` (chunk)

- **Purpose:** This chunk is the FR-V simulator’s “simple” instruction timing/model layer. It defines a very large set of `model_simple_*` handlers, each returning cycle cost for one decoded instruction, and starts the `frv_timing[]` table that maps `FRVBF_INSN_*` opcodes to model callbacks plus execution-unit timing metadata.

- **Important symbols/configuration:**
  - `model_simple_*` functions all share the same shape:
    - recover decoded operands via `const ARGBUF *abuf = SEM_ARGBUF((SEM_ARG) sem_arg);`
    - grab descriptor `const IDESC *idesc = abuf->idesc;`
    - initialize `referenced = 0`
    - call `frvbf_model_simple_u_exec(current_cpu, idesc, 0, referenced)`
    - return accumulated `cycles`
  - `FLD(f)` is repeatedly rebound to a format-specific decoded field struct, e.g. `abuf->fields.sfmt_cstbfu.f`, `sfmt_bceqlr`, `sfmt_cfmadds`, `sfmt_cmqmachs`.
    - In this chunk the macro is usually unused except to lock each wrapper to the correct decode format.
  - `abuf->written` is copied to `insn_referenced` but marked `UNUSED` in these wrappers, suggesting richer models may consume register-write dependency info even though the simple model does not.
  - `frv_timing[]` entries have the form:
    - `{ FRVBF_INSN_..., model_frv_..., { { (int) UNIT_FRV_U_EXEC, 1, 1 } } }`
    - visible timing metadata is almost uniformly one `UNIT_FRV_U_EXEC` slot with latency/issue values `1, 1`.
  - The table covers many instruction classes visible here: stores, conditional loads/stores, branches, traps, cache/TLB ops, FP moves/conversions/arithmetic, media/SIMD-ish ops, accumulator ops.

- **Dependencies:**
  - Core simulator types/macros: `SIM_CPU`, `CPU`, `ARGBUF`, `IDESC`, `SEM_ARG`, `SEM_ARGBUF`, `UNUSED`.
  - Decode-format-specific field unions under `abuf->fields.sfmt_*`.
  - Timing/model helpers: `frvbf_model_simple_u_exec`.
  - Instruction identity/configuration: `FRVBF_INSN_*` enum values, `INSN_TIMING`, `UNIT_FRV_U_EXEC`.
  - The `frv_timing[]` table depends on a parallel set of `model_frv_*` callbacks, which are referenced here but mostly defined outside this visible chunk.

- **Integration role:**
  - These wrappers are the glue between decoded instruction arguments and the simulator’s generic simple execution-unit timing routine.
  - `frv_timing[]` is the dispatch/config table the simulator can use to look up per-opcode timing behavior and execution-unit occupancy.
  - The repetitive one-call wrappers imply this file supports multiple model granularities: the “simple” model collapses many instructions onto identical `U_EXEC` timing, while other `model_frv_*` functions likely provide specialized behavior where needed.

- **Risks / maintenance concerns:**
  - Extremely high repetition makes copy/paste or generator-template mistakes hard to spot. The main failure mode is pairing an opcode/function name with the wrong `sfmt_*` decode layout.
  - Because most wrappers ignore decoded fields and dependency info, the simple model likely under-models hazards, memory effects, or variable-latency behavior.
  - `frv_timing[]` is tightly coupled to opcode enums and callback names; enum drift or missing table entries would silently break timing dispatch.
  - The comment about assuming `UNIT_NONE == 0` indicates termination/encoding conventions matter; changing unit enum layout would be risky.

- **Study notes:**
  - Treat `model_simple_*` as mostly generated boilerplate and focus review effort on places where the decode format changes, because that is where mismatches are most likely.
  - The more interesting artifact in this chunk is `frv_timing[]`: it shows which instructions get dedicated `model_frv_*` handlers versus generic simple wrappers and reveals the simulator’s timing abstraction (`unit`, issue count, latency).
  - Useful slices to compare later:
    - one plain store/load family (`st*`, `ld*`)
    - one branch family (`b*`, `fb*`, `*lr`)
    - one FP family (`fadd*`, `fcmp*`, `fmadd*`)
    - one media/accumulator family (`m*`, `mq*`, `cm*`)
  - This chunk starts mid-function and ends mid-table, so any conclusions about completeness or default fallbacks should be treated as local to the visible region only.

### Chunk 12: `chunk-9bba2710f08e-00012-of-00013`

## `sources/binutils-gdb/sim/frv/model.c`

This chunk is a large, table-driven timing model for the FR-V simulator. It defines `static const INSN_TIMING ..._timing[]` arrays per CPU variant, mapping each `FRVBF_INSN_*` opcode to a model callback such as `model_fr550_add` and a small execution-resource tuple using variant-specific unit enums like `UNIT_FR550_U_INTEGER` or `UNIT_FR500_U_BRANCH`. The visible chunk finishes one generic/earlier table, then shows substantial portions of `fr550_timing`, `fr500_timing`, `tomcat_timing`, and the start of `fr400_timing`.

Important symbols/configuration visible here:
- `INSN_TIMING`: per-instruction timing record type.
- `FRVBF_INSN_*`: instruction/opcode IDs used as table keys.
- `model_<variant>_<insn>`: per-variant modeling hooks; these likely encode instruction-specific scheduling/latency behavior beyond the unit tuple.
- `UNIT_<variant>_U_*`: execution resources, with fine-grained categories on newer cores:
  - `fr550`: `U_INTEGER`, `U_IDIV`, `U_IMUL`, `U_BRANCH`, `U_TRAP`, `U_CHECK`, `U_FLOAT_*`, `U_MEDIA_*`, `U_COMMIT`, cache/TLB units, etc.
  - `fr500`: similar but with different specialization such as `U_BARRIER`, `U_MEMBAR`, `U_FLOAT_DUAL_*`, `U_MEDIA_*`.
  - `tomcat`: almost everything collapses to `UNIT_TOMCAT_U_EXEC`, indicating a much simpler timing/resource model.
  - `fr400`: intermediate granularity, with explicit integer/load/store/branch/trap units but many `N*` forms falling back to `U_EXEC`.
- The resource tuple is usually `{ unit, 1, 1 }`, but some `fr550` entries use `{ ..., 1, 3 }`, showing longer occupancy/throughput for selected dual-float ops such as `FDCMPS`, `FMAS`, `FMSS`, `CFMAS`, `CFMSS`, and several `FD*`/`NFD*` operations.

Dependencies and integration role:
- This code depends on opcode definitions, unit-enum definitions, model callback declarations, and the `INSN_TIMING` layout from elsewhere in the simulator.
- Its integration role is central to instruction scheduling/performance simulation: the simulator can choose a timing table by target core and then derive functional-unit usage and variant-specific behavior from these arrays.
- The strong naming regularity suggests these tables are likely generated or maintained in lockstep with instruction-set descriptions and simulator model code.

Variant-specific study notes:
- `fr550` is the richest visible model. It distinguishes many microarchitectural resources and explicitly models branch, trap, check, float convert/div/sqrt/compare, media subfamilies, and cache/TLB/control instructions.
- `fr500` also has detailed units, but several classifications differ from `fr550`. Examples visible here:
  - `BAR` and `MEMBAR` use dedicated `U_BARRIER`/`U_MEMBAR` on `fr500`, but generic `U_EXEC` on `fr550`.
  - Many dual-float operations on `fr500` use dedicated `U_FLOAT_DUAL_*` units with `{1,1}`, while `fr550` often maps related ops either to `U_EXEC` or to `{1,3}` on special dual-float resources.
  - `LDQ`/`STQ` families are modeled as GR/FR load-store on `fr500`, but often as generic `U_EXEC` on `fr550`.
- `tomcat` appears intentionally coarse: almost every opcode, including loads, stores, branches, FP, media, and checks, uses the same `U_EXEC` unit. That implies a functional but low-fidelity model.
- `fr400` starts with a more differentiated model than `tomcat`, but less specialized than `fr550`/`fr500`.

Risks:
- The tables are extremely repetitive and manually error-prone if not generated. A single wrong unit or callback silently changes simulator timing for one opcode/core combination.
- Cross-core inconsistencies are hard to audit because semantic differences and simplifications are mixed together in raw initializer data.
- The visible pattern relies on exact positional alignment between `FRVBF_INSN_*`, callback names, and units; missing or misordered entries would be easy to introduce and hard to spot in review.
- Because this is only a partial file view, correctness of table coverage, ordering guarantees, and consumer logic cannot be verified from the chunk alone.

Study pointers:
- Compare one opcode family across cores to understand modeling philosophy: branches (`BRA` family), barriers/cache ops (`BAR`, `MEMBAR`, `ICI`, `DCI`), FP dual ops (`FDCMPS`, `FMAS`, `FDADDS`), and media ops (`MQ*`, `MC*`, `MMUL*`).
- Pay attention to `N*`, `C*`, `F*`, `FC*`, `MQ*`, and `MD*` prefixes; the tables show these naming conventions are meaningful for timing/resource selection.
- If researching simulator behavior, the next useful artifacts would be the `INSN_TIMING` struct definition and the code that selects/consumes these timing arrays.

### Chunk 13: `chunk-9bba2710f08e-00013-of-00013`

## `sources/binutils-gdb/sim/frv/model.c`

This chunk is the back half of the FR-V simulator model-definition file. It finishes `fr400_timing[]`, defines complete `fr450_timing[]` and `simple_timing[]` tables, then registers per-machine model metadata and CPU initialization hooks. The visible code is mostly declarative: it maps each `FRVBF_INSN_*` opcode to a model-specific timing function such as `model_fr450_add` and to one or more execution-unit tags like `UNIT_FR450_U_INTEGER`, `UNIT_FR450_U_BRANCH`, or `UNIT_SIMPLE_U_EXEC`.

Important symbols and configuration:
- `INSN_TIMING` arrays (`fr400_timing`, `fr450_timing`, `simple_timing`) are the core scheduling/profile tables.
- `WITH_PROFILE_MODEL_P` controls whether timing tables are compiled in; `TIMING_DATA(td)` becomes either `td` or `0`.
- `WITH_FAST` selects `frvbf_engine_run_fast` vs `frvbf_engine_run_full`.
- `WITH_SCACHE` affects `frvbf_imp_properties.scache` sizing.
- `frv_model_init`, `fr550_model_init`, `fr500_model_init`, `tomcat_model_init`, `fr400_model_init`, `fr450_model_init`, `simple_model_init` allocate per-CPU model-private state with `zalloc(sizeof(MODEL_*_DATA))`.
- `frvbf_prepare_run` lazily initializes `CPU_IDESC(cpu)` via `frvbf_init_idesc_table`.
- `frvbf_get_idata` exposes `CPU_IDESC(cpu)[inum].idata` to the generic simulator.
- `frv_init_cpu` and its per-machine clones wire register accessors, PC accessors, instruction-name lookup, opcode count, and engine entrypoints into `SIM_CPU`.
- `frv_models[]`, `fr450_models[]`, etc. and `const SIM_MACH ..._mach` bind user-visible machine names to model tables and init functions.

Dependencies visible in the chunk:
- Simulator framework types/macros: `SIM_CPU`, `SIM_MODEL`, `SIM_MACH`, `SIM_MACH_IMP_PROPERTIES`, `CPU_*`, `CPU_MODEL_DATA`.
- CGEN-generated instruction metadata: `CGEN_INSN`, `FRVBF_INSN__MAX`, `cgen_insn_name`, `FRVBF_INSN_*`.
- FR-V backend helpers/engines: `frvbf_fetch_register`, `frvbf_store_register`, `frvbf_h_pc_get`, `frvbf_h_pc_set`, `frvbf_engine_run_full`, `frvbf_engine_run_fast`, `frvbf_init_idesc_table`.
- Model-private structs and unit enums: `MODEL_FR450_DATA`, `UNIT_FR450_U_*`, `UNIT_SIMPLE_U_*`, etc.

Integration role:
- These tables are the bridge between decoded instructions and model-aware simulation/profiling.
- `SIM_MACH` instances such as `fr450_mach` and `simple_mach` expose architecture variants to the simulator core, each with width info (`32, 32`), available models, implementation properties, and startup hooks.
- The `simple` model intentionally collapses nearly every instruction onto `UNIT_SIMPLE_U_EXEC`, making it a functional or coarse-grained fallback rather than a detailed pipeline model.

Risks and review points:
- The timing tables are enormous, repetitive data blocks; manual maintenance risk is high, especially silent copy/paste misclassification of execution units or handler names.
- There are visible outliers worth checking against the generator/spec: `FRVBF_INSN_FTIRA` in `fr450_timing[]` uses `UNIT_FR450_U_EXEC` while neighboring trap-family entries use `UNIT_FR450_U_TRAP`; `FRVBF_INSN_CLDDF` is assigned `UNIT_FR450_U_GR_LOAD` while nearby floating loads mostly use `UNIT_FR450_U_FR_LOAD`.
- Per-machine `*_init_cpu` functions are near-identical boilerplate, so divergence bugs can appear if one variant is edited and others are missed.
- If `WITH_PROFILE_MODEL_P` is off, machine descriptors still exist but timing pointers become `0`; any downstream code must tolerate absent timing data.

Study notes:
- Read this chunk as two layers: first, opcode-to-unit timing declarations; second, machine registration and CPU wiring.
- The timing-array order appears to follow the global opcode enum, which makes diffing generated output easier but also makes human auditing difficult.
- `simple_timing[]` is useful as a baseline when comparing more detailed model tables because it shows the same opcode surface with almost no pipeline specialization.
