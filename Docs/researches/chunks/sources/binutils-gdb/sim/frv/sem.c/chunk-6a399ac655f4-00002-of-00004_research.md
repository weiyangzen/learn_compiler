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
