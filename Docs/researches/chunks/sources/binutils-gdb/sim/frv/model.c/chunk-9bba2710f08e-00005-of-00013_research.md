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
