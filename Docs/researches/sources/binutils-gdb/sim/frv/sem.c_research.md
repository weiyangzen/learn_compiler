# Research: sources/binutils-gdb/sim/frv/sem.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/frv/sem.c`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/sem.c/chunk-6a399ac655f4-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/sem.c/chunk-6a399ac655f4-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/sem.c/chunk-6a399ac655f4-00003-of-00004_research.md` |
| 4 | 786432-821562 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/sem.c/chunk-6a399ac655f4-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6a399ac655f4-00001-of-00004`

## `sources/binutils-gdb/sim/frv/sem.c`

Machine-generated CGEN semantic implementation for the `frvbf` simulator target. This visible chunk defines many `static SEM_PC` instruction handlers via `SEM_FN_NAME(frvbf, ...)`, covering arithmetic/logic, condition-code updates, loads/stores, register moves, swaps, and a large set of integer/floating branch forms. The file is clearly dispatch-facing simulator code rather than hand-maintained logic.

Important configuration and symbols:
- `WANT_CPU frvbf` / `WANT_CPU_FRVBF` select the target CPU model.
- `FAST_P` switches naming (`_semf_` vs `_sem_`) and disables `CGEN_TRACE_RESULT` in fast builds.
- `GET_ATTR`, `SEM_NEXT_VPC`, `SEM_ARGBUF`, `ARGBUF`, and `FLD(...)` macros tie handlers to decoded instruction fields and next-PC calculation.
- Most state mutation is deferred through `sim_queue_*` helpers (`sim_queue_fn_si_write`, `sim_queue_qi_write`, `sim_queue_pc_write`, etc.), suggesting ordered commit/hazard modeling instead of immediate writes.
- `abuf->written` bitmasks are populated for many conditional/update forms, so downstream scheduling/scache logic can know which outputs were actually produced.
- Special scache/PBB hooks appear in `x_before`, `x_after`, `x_begin`, `x_chain`, `x_cti_chain` under `WITH_SCACHE_PBB_FRVBF`.

Dependencies visible in this chunk:
- Includes: `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`.
- Heavy use of helper APIs/macros not defined here: register accessors (`GET_H_GR`, `GET_H_FR_INT`, `GET_H_SPR`, `CPU(h_iccr[..])`, `CPU(h_fccr[..])`), memory helpers (`frvbf_read_mem_*`, `frvbf_write_mem_*`), branch modeling (`frvbf_model_branch`), exception-aware loads (`frvbf_check_non_excepting_load`), arithmetic helpers (`frvbf_signed_integer_divide`, `frvbf_shift_left_arith_saturate`, `frvbf_iacc_cut`, `frvbf_set_icc_for_shift_*`), and quad-load/store helpers.

Integration role:
- This file is the instruction-semantics layer between decode and simulator state updates.
- Handlers read decoded operands from `abuf->fields.sfmt_*`, compute results with CGEN ops (`ADDSI`, `SUBSI`, `MULDI`, etc.), and queue architectural state changes.
- Control-flow instructions model prediction/branch behavior with `frvbf_model_branch` before optionally queueing PC writes.
- Memory forms encode architectural variants directly: plain, conditional (`c*`), non-excepting (`n*`), update/autoincrement (`*u`), immediate-offset (`*i`), and double/quad register forms.

Notable patterns in the visible code:
- Arithmetic/logical base ops (`add`, `sub`, `and`, `or`, `xor`, shifts) have direct register-to-register and immediate families.
- `*cc` and `*xcc` forms explicitly manipulate integer condition-code bits in `h_iccr`; floating and branch conditions read from `h_fccr`/`h_cccr`.
- Saturating and accumulator ops (`smass`, `smsss`, `addss`, `subss`, `slass`, `scutss`) embed overflow handling inline or delegate to helpers.
- Loads/stores cover GR, FR integer views, CPR, double/quad transfers, and swap instructions; some guard writes when destination register index is zero.
- Update-address forms call `frvbf_force_update(current_cpu)` after queueing base-register changes, indicating ordering/visibility requirements.
- Link-register branch families use SPR indices `272` and `273` directly in this chunk, with countdown-style conditional behavior in `bctrlr`/`bcralr`/related forms.

Risks and maintenance concerns:
- Because this is generated and extremely repetitive, correctness depends more on the CGEN spec/generator than on this C file; manual edits would be fragile.
- `abuf->written` bit positions vary by format and instruction family, so any consumer bug or generator mismatch could cause subtle scheduling/state visibility errors.
- Auto-update memory forms have alias-sensitive behavior (`if (NESI(f_GRi, f_GRk))`) that must stay consistent with architecture rules.
- Branch conditions are encoded through manual bit tests on `iccr`/`fccr`; these are easy to misread during debugging and should be traced back to flag layout definitions.
- Non-excepting loads delegate almost all safety semantics to `frvbf_check_non_excepting_load`; this file alone is insufficient to verify fault behavior.

Study notes:
- Read this by instruction family, not function-by-function; the generator emits templates with small operand/flag variations.
- Track `sfmt_*` structs to understand operand encoding groups.
- For real behavior questions, cross-reference the delegated helpers: divide, memory access, quad transfers, branch modeling, ICC update helpers, and scache hooks.
- Since this is only chunk `00001-of-00004`, visible coverage ends mid-handler (`bclelr`), so later instruction classes are not available from this prompt.

### Chunk 2: `chunk-6a399ac655f4-00002-of-00004`

`sources/binutils-gdb/sim/frv/sem.c` (partial chunk)

This chunk is a dense instruction-semantics slab for the FR-V simulator backend: one `static SEM_PC SEM_FN_NAME(frvbf, ...)` function per opcode, using decoded `ARGBUF` fields and deferred `sim_queue_*` writes to model architected state changes. The dominant pattern is: bind `FLD(...)` to a decode format, compute `vpc = SEM_NEXT_VPC(...)`, evaluate instruction-specific logic, queue register/PC writes, optionally set `abuf->written`, then return `vpc`. It reads like CGEN-generated code rather than hand-written control logic.

Important visible symbol families:
- Decode/runtime plumbing: `ARGBUF`, `SEM_ARG`, `SEM_PC`, `SEM_NEXT_VPC`, `CPU(...)`, `GET_H_*`, `FLD(...)`, `CGEN_TRACE_RESULT`.
- Deferred state updates: `sim_queue_pc_write`, `sim_queue_fn_si_write`, `sim_queue_fn_sf_write`, `sim_queue_fn_df_write`, `sim_queue_qi_write`, `sim_queue_fn_hi_write`.
- FR-V helpers: `frvbf_model_branch`, `frvbf_h_spr_set`, `frvbf_set_write_next_vliw_addr_to_LR`, `frv_rett`, `frv_itrap`, cache helpers (`frvbf_*cache_*`), NE/commit helpers (`frvbf_set_ne_index`, `frvbf_clear_ne_flags`, `frvbf_commit`), media helpers (`frvbf_cut`, `frvbf_media_cut[_ss]`, `frvbf_media_average`).
- FPU abstraction: `CGEN_CPU_FPU(current_cpu)->ops->...` for scalar/double conversion, compare, arithmetic, sqrt, sign/abs.

Major integration roles visible here:
- Integer and FP branch families (`bc*lr`, `fcb*lr`) use condition-code register bitfields (`h_iccr`, `h_fccr`) plus SPRs `272/273` as branch target / loop counter state. Many `*lr` forms decrement `SPR 273`, then branch to `SPR 272` depending on both condition code bits and `f_ccond`.
- Control-flow ops (`jmpl`, `calll`, `jmpil`, `callil`, `call`, `rett`) update the PC via queued writes and model branch behavior; link variants also schedule LR/VLIW return-address handling.
- Trap/test ops (`teq`, `tne`, `tle`, `ftne`, `tieq`, etc.) are mostly condition wrappers around `frv_itrap`, keyed off ICCR/FCCR bits and sometimes immediate operands.
- Condition-register instructions (`andcr`, `orcr`, `ck*`, `cck*`, `fck*`, `cfck*`) translate integer/FP condition codes into `h_cccr[]` values, with an apparent convention of `3` / `2` / `0` for ready / false / disabled-style states.
- Cache/TLB/system ops are mixed: some call concrete helpers (`ici`, `dci`, `icei`, `dcei`, `dcf`, `dcef`, `icpl`, `dcpl`, `icul`, `dcul`), while many others are explicit `nop` placeholders (`rei`, `witlb`, `wdtlb`, `itlbi`, `dtlbi`, `bar`, `membar`, `lrai`, `cop1`, `cop2`, etc.).
- FP/media sections implement scalar, paired, and wider packed operations over adjacent FRs, often with `n*` variants that additionally mark NE indices.

Dependencies and assumptions visible in the code:
- Condition evaluation is encoded directly with bitwise expressions over ICCR/FCCR bits, not abstract helper predicates. That ties correctness tightly to bit layout assumptions in `h_iccr[]`/`h_fccr[]`.
- Writes are intentionally deferred through simulator queue helpers, so instruction ordering and hazard modeling depend on the queue semantics outside this chunk.
- FP behavior is delegated to the FPU ops table with `FPCONV_DEFAULT`; rounding, exceptions, NaN ordering, and comparison edge cases live behind that interface.
- Several multi-register ops assume adjacent-register packing (`ADDSI(..., 1/2/3)`), and some media instructions enforce alignment explicitly (`mdcutssi` checks even accumulator/register indices).

Risks and sharp edges:
- The code is highly repetitive and mechanically expanded, so semantic bugs will likely appear as copy/paste generation errors across whole instruction families rather than isolated hand-written mistakes.
- Many architecturally named instructions are stubbed as `nop`; if the simulator claims support for those opcodes elsewhere, behavior may be silently incomplete.
- Branch/test condition formulas are opaque inline expressions; auditing them against FR-V ISA docs will be tedious but necessary, especially the mixed `ORIF/XORBI/NOTBI` cases.
- `written` bit positions vary by format and are manually ORed; incorrect bit bookkeeping could break downstream dependency tracking or tracing.
- Some paired/vectorized FP instructions set NE indices before each component write; that sequencing likely matters for exception bookkeeping and is easy to misunderstand if modified.

Study notes:
- Treat this chunk as generated semantics glue, not a place with much local abstraction.
- Read by opcode family, not linearly: `bc*lr` / `fcb*lr`, trap/test families, `ck*`/`cck*`, cache/TLB ops, scalar FP, paired FP, media integer ops.
- If you need to validate behavior, start from shared helper contracts (`frvbf_model_branch`, `frv_itrap`, `frvbf_commit`, `frvbf_media_*`, FPU ops table) because these tiny wrappers mostly expose wiring and decode-field usage.

### Chunk 3: `chunk-6a399ac655f4-00003-of-00004`

## `sources/binutils-gdb/sim/frv/sem.c` (chunk)

This chunk is the FR-V simulator’s semantic implementation layer for media/SIMD-style instructions and accumulator operations. Each `SEM_FN_NAME(frvbf,...)` function executes one decoded instruction against `SIM_CPU`, using `ARGBUF` field layouts (`sfmt_*`) plus `SEM_NEXT_VPC` for PC advance. The code ends with the tail of `sem_fns[]`, which maps opcode IDs such as `FRVBF_INSN_MQMACHS` to these handlers, so this file sits directly on the decode-to-execute boundary.

Important symbols and patterns:
- Register access is macro-driven: `GET_H_FR_INT`, `GET_H_FR_HI/LO`, `GET_H_ACC40S/U`, `GET_H_ACCG`, `CPU(h_cccr[..])`, `CPU(h_fccr[..])`.
- Writes are deferred through simulator queue helpers like `sim_queue_fn_hi_write`, `sim_queue_fn_si_write`, `sim_queue_fn_di_write`, and logged with `CGEN_TRACE_RESULT`.
- `abuf->written` bitmasks track which architectural destinations were touched; many handlers first “re-queue” source registers with `frv_ref_SI(...)` before partial writes, which looks like hazard/state-preservation bookkeeping for overlapped subregister updates.
- Guards are pervasive: `frvbf_media_register_not_aligned`, `frvbf_media_acc_not_aligned`, `frvbf_media_cr_not_aligned`, `frvbf_check_acc_range`, and `frvbf_media_overflow`.

Visible instruction families:
- Packed halfword shifts/rotates/combine: `msrahi`, `mdrotli`, `mcplhi`, `mcpli`, `mqsllhi`, `mqsrahi`.
- Saturating packed arithmetic and comparisons, with signed/unsigned and conditional/quad variants: `maddhss`, `maddhus`, `msubhss`, `msubhus`, `cmadd*`, `cmsub*`, `mqadd*`, `mqsub*`, `cmqadd*`, `cmqsub*`, `mcmpsh`, `mcmpuh`, `msaths`, `msathu`, `mqsaths`.
- Specialized lane-wise media ops: `mabshs`, `mqlclrhs`, `mqlmths`, `mexpdhw`, `mexpdhd`.
- Data rearrangement/packing: `mpackh`, `mdpackh`, `munpackh`, `mdunpackh`, `mbtoh`, `mhtob`, `mbtohe`.
- Accumulator arithmetic and MAC pipelines over signed/unsigned 40-bit accumulators: `maddaccs`, `msubaccs`, `mdaddaccs`, `mdsubaccs`, `masaccs`, `mdasaccs`, `mmul*`, `mmach*`, `mqmul*`, `mqmach*`, `mqxmach*`, `mcpx*`, `mqcpx*`, plus conditional forms.
- Control-ish helpers/placeholders: `mnop`, `fnop`, `mclracc_*`, `mrdacc`, `mrdaccg`, `mwtacc`, `mwtaccg`, `mcop1`, `mcop2`.

Dependencies and integration role:
- This code depends on a larger CGEN/binutils simulator framework: opcode enums, field format structs, arithmetic macros (`ADDDI`, `EXTHIDI`, `ZEXTHIDI`, `MAKEDI`, etc.), and helper callbacks for exceptions/overflow.
- The implementation is tightly coupled to FR-V subregister layout: many handlers treat one integer register as packed halfwords/bytes and quad forms require even register indices.
- Conditional instructions use `CPU(h_cccr[CCi]) == (cond | 2)` as their execution gate; compare instructions write `CPU(h_fccr[..])` with encoded relation values (`2`, `4`, `8`, fallback `1`).

Risks and audit points:
- The file is highly repetitive and macro-heavy, so signed/unsigned or lane-order copy/paste mistakes would be hard to spot. The paired `*hss/*hus`, `mq*`, and conditional variants deserve diff-based auditing.
- Saturation bounds are embedded as literals/macros (`32767`, `-32768`, `65535`, `MAKEDI(127, 0xffffffff)`, `MAKEDI(255, 0xffffffff)`); correctness depends on matching FR-V architectural width and signedness exactly.
- Alignment checks vary by instruction family (`FRk` even, `ACC40Sk` multiple-of-2 or 4, `FCCk` even). These are easy regression points if instruction formats change.
- Some unsigned accumulator paths still write through `frvbf_h_acc40S_set` in visible code (`mcpxru`, `mcpxiu`, `mqcpxru`, `mqcpxiu`), which may be intentional reuse or a subtle type-path inconsistency worth verifying against surrounding definitions.

Study notes:
- Read this chunk as generated semantic templates rather than hand-written algorithms; most handlers follow: validate alignment/range -> compute temporary lane values -> saturate/queue writes -> set `written`.
- The best anchors for understanding are the helper families: `GET_H_FR_*`/`GET_H_ACC*`, `sim_queue_fn_*_write`, and overflow/alignment callbacks.
- `sem_fns[]` confirms the simulator dispatch model: decoded instruction enum selects one semantic executor, so any bug here directly changes simulated ISA behavior.

### Chunk 4: `chunk-6a399ac655f4-00004-of-00004`

## `sources/binutils-gdb/sim/frv/sem.c`

**Purpose:** This chunk is the tail of a large semantic-dispatch table plus the initializer that installs those semantic handlers into the simulator’s instruction-descriptor table. It does not implement instruction behavior directly; it binds opcode/index constants to per-instruction semantic functions.

**Important symbols/configuration:**
- `sem_fns[]`: array of `{ instruction_index, semantic_fn }` pairs. Each entry maps an `FRVBF_INSN_*` selector to `SEM_FN_NAME(frvbf, ...)`.
- `{ 0, 0 }`: sentinel terminator for the table walk.
- `SEM_FN_NAME(frvbf, init_idesc_table)(SIM_CPU *current_cpu)`: fills the current CPU’s `IDESC` table with semantic function pointers.
- `FAST_P`: compile-time split deciding whether to populate `idesc_table[..].sem_fast` or `idesc_table[..].sem_full`.
- `SEM_FN_NAME(frvbf, x_invalid)`: fallback handler installed when an instruction is not valid for the current machine.

**Dependencies visible here:**
- Simulator CPU/descriptor APIs: `SIM_CPU`, `IDESC`, `CPU_IDESC`, `CPU_MACH`, `MACH_NUM`.
- CGEN instruction metadata: `CGEN_INSN`, `CGEN_INSN_VIRTUAL_P`, `CGEN_INSN_MACH_HAS_P`.
- The `idata` field inside each `IDESC` entry must already point at decoded instruction metadata before this initializer runs.

**Integration role:**
- The long mapping list covers many ISA families in one table: integer ALU, loads/stores, branches/calls/traps, cache/TLB/system ops, FP ops, and FR-V media/DSP-style instructions.
- `init_idesc_table` is the bridge from static instruction metadata to runtime execution: for each instruction index, it selects the correct semantic callback for the active machine variant.
- Machine filtering is explicit: a handler is only installed if the instruction is virtual or supported by `mach_num`; otherwise execution is routed to `x_invalid`.

**Risks and maintenance concerns:**
- Table/index drift is the main risk: if an `FRVBF_INSN_*` constant, `idata` entry, or semantic function name changes out of sync, dispatch will silently bind the wrong behavior.
- `FAST_P` creates two execution paths (`sem_fast` vs `sem_full`); both need equivalent coverage elsewhere, but this chunk shows only the registration side.
- Validity depends on `idata` and machine metadata being correct. Bad `CGEN_INSN_MACH_HAS_P` data would misclassify instructions as executable or invalid.
- The table is large and repetitive, which suggests generation; hand edits would be error-prone.

**Study notes:**
- Treat this chunk as dispatch plumbing, not semantic logic.
- The naming scheme is useful for navigation: e.g. `cf*`, `nf*`, `fd*`, `mq*`, `cm*` appear to encode instruction families/variants, but their exact meaning is not provable from this chunk alone.
- If researching behavior, the next step is to find the actual `SEM_FN_NAME(frvbf, <op>)` definitions and the `IDESC`/`CGEN_INSN` setup path.
