# Chunk Research: chunk_8fbd753bd516_0002

Source path: `sources/valgrind/VEX/priv/host_s390_defs.c`
Line range: 9747-10614

## Scope

This chunk is the final code-emission and runtime-patching section of the s390 host backend definitions file. It starts inside the tail of `s390_insn_xdirect_emit`, then covers emitters for indirect and assisted exits, event checks, profile-counter increments, vector operations, the top-level `emit_S390Instr` dispatcher, and public patching hooks for profile increments and direct-chain/unchain operations.

The file ends in this chunk. Earlier definitions for instruction constructors, register usage, pretty-printing, scalar/floating/DFP emitters, and the beginning of `s390_insn_xdirect_emit` are outside the requested range.

## APIs And Entry Points

- `emit_S390Instr(...)`: public backend entry point that emits machine code for one `s390_insn`, returns the byte count, and sets `*is_profinc` when a profile-increment template is emitted.
- `evCheckSzB_S390(void)`: public size query for `S390_INSN_EVCHECK`; must stay synchronized with `s390_insn_evcheck_emit`.
- `patchProfInc_S390(...)`: public post-translation patch hook for the `S390_INSN_PROFINC` template. It patches the placeholder 64-bit counter address and returns a `VexInvalRange`.
- `chainXDirect_S390(...)`: public runtime patch hook that rewrites an xdirect chain-me stub to jump directly to translated code, using either a short `BRCL` form or the original long load-and-branch form.
- `unchainXDirect_S390(...)`: public runtime patch hook that restores a previously chained xdirect site back to the dispatcher chain-me target.
- Static emit helpers in this chunk include `s390_xdirect_patchable_len`, `s390_insn_xindir_emit`, `s390_insn_xassisted_emit`, `s390_insn_evcheck_emit`, `s390_insn_profinc_emit`, `s390_insn_vec_amodeop_emit`, `s390_insn_vec_amodeintop_emit`, `s390_insn_vec_binop_emit`, `s390_insn_vec_triop_emit`, and `s390_insn_vec_replicate_emit`.
- The chunk also contains the final emitted branch for `s390_insn_xdirect_emit` and the conditional-branch fixup at the end of that function, but the function's setup begins before line 9747.

## Control Flow

- The visible tail of `s390_insn_xdirect_emit` emits `BCR always,tchain_scratch` after the patchable `s390_tchain_load64` sequence. If the xdirect is conditional, it backpatches the reserved 4-byte `BRC` at `ptmp` with the inverse condition and a halfword displacement over the xdirect sequence.
- `s390_insn_xindir_emit` asserts that `disp_cp_xindir` is present, optionally reserves a conditional skip branch, stores the dynamic destination register into the guest IA slot, loads the xindir dispatcher continuation into `S390_REGNO_TCHAIN_SCRATCH`, branches through it, and then backpatches the conditional skip.
- `s390_insn_xassisted_emit` follows the xindir shape but maps `IRJumpKind` to a `VEX_TRC_JMP_*` trace value, loads that value into `S390_REGNO_GUEST_STATE_POINTER`, then branches to the assisted dispatcher continuation. Unexpected jump kinds print the kind and panic.
- `s390_insn_evcheck_emit` emits fixed-size code: decrement the 32-bit dispatch counter with `ASI`; branch over failure when the counter remains non-negative; otherwise load `fail_addr` into `S390_REGNO_TCHAIN_SCRATCH` and branch through it. It asserts that its emitted length equals `evCheckSzB_S390()`.
- `s390_insn_profinc_emit` emits a patchable 64-bit immediate-load template with address zero followed by `AGSI +1` through the scratch register.
- The vector emitters are switch dispatchers from backend vector operation tags to concrete z/Architecture vector emit functions. Unsupported tags panic; `vec_binop` also prints the instruction before panicking.
- `emit_S390Instr` is a large switch over `insn->tag`. Each case delegates to the corresponding static emitter. The helper-call case treats `end == buf` as failure and jumps to the common panic path. The profinc case asserts this is the first profile increment reported through the passed flag.
- `chainXDirect_S390` first verifies the existing unchained long-form sequence, chooses a short or long patch form, writes the replacement, and returns the invalidation range. It intentionally forces a long form every 1024 short-form opportunities to preserve verifier coverage.
- `unchainXDirect_S390` recognizes either the short `BRCL` form with zero-filled padding or the long `s390_tchain_load64` plus `BR` form, verifies the expected target, then rewrites the site back to `BASR` plus `s390_tchain_load64(disp_cp_chain_me)` and conditionally re-emits `BCR`.

## State And Data Effects

- These routines write machine-code bytes into caller-provided code buffers and return updated buffer pointers or emitted byte counts.
- Transfer emitters update guest IA in guest state before leaving generated code. Xdirect stores an immediate guest destination; xindir and xassisted store the value from the instruction's destination HReg.
- Xassisted repurposes `S390_REGNO_GUEST_STATE_POINTER` to carry the VEX transfer-control reason to the dispatcher. This is intentional state transfer to the runtime continuation, not a normal guest-state pointer use.
- Event-check code mutates the guest state's dispatch counter and may branch to the guest state's fail address.
- Profile increment code mutates a counter address that is not known during translation; `patchProfInc_S390` installs that address later by modifying the immediate halves in the generated `IIHF`/`IILF` sequence.
- Direct chaining mutates already-emitted code in place. `chainXDirect_S390` replaces the patchable xdirect payload; `unchainXDirect_S390` restores the dispatcher form and rewrites the BASR that precedes the patchable load sequence.
- `chainXDirect_S390` owns a static `shortCTR` counter. The comment notes weak thread-safety; races only affect whether the short or long form is chosen, but the static is shared state.

## Dependencies

- All emission depends on lower-level `s390_emit_*` helpers defined earlier in the same file, including scalar branch/store/immediate helpers and many vector emitters such as `s390_emit_VA`, `s390_emit_VFCE`, `s390_emit_VPERM`, and `s390_emit_VREP`.
- Translation-chaining code depends on helpers just before this chunk: `s390_tchain_load64`, `s390_tchain_load64_len`, `s390_tchain_verify_load64`, `s390_tchain_patch_load64`, `s390_insn_is_BRCL`, `s390_insn_is_BR`, and `S390_BASR_LEN`.
- Instruction layout comes from `s390_insn` and its union variants in `host_s390_defs.h`. This chunk assumes constructors have populated the correct variant for each `insn->tag`.
- Transfer and event-check emitters depend on `s390_amode` operands being `S390_AMODE_B12`; constructors assert this, and the emitters assert it again before using base register plus displacement.
- Public patch functions depend on VEX runtime types and constants: `VexEndness`, `VexInvalRange`, `HWord`, `Addr`, `Addr64`, `IRJumpKind`, and `VEX_TRC_JMP_*`.
- Dispatch entry pointers are passed from the caller: `disp_cp_chain_me_to_slowEP`, `disp_cp_chain_me_to_fastEP`, `disp_cp_xindir`, and `disp_cp_xassisted`.
- Vector emitters depend on `s390_getM_from_size(size)` for element-size encoding and on tag enums whose ordering and meaning are defined in the header and selected by the instruction selector.

## Invariants And Assumptions

- `emit_S390Instr` asserts `sizeof(s390_insn) == 32`, preserving a backend storage-size constraint.
- Every emitted instruction must fit in the caller-provided `nbuf`; this is checked only after emission with `vassert(end - buf <= nbuf)`.
- Conditional transfer backpatches use halfword displacements and assert the skip range is positive and below `1 << 16`.
- Xdirect patching is tightly coupled to the byte layout emitted by `s390_insn_xdirect_emit`: `BASR` immediately precedes the patchable `s390_tchain_load64`, followed by a `BCR` through `S390_REGNO_TCHAIN_SCRATCH`.
- `s390_xdirect_patchable_len()` returns `s390_tchain_load64_len() + S390_BASR_LEN`, even though the line-9747 patchable region comment covers the load plus branch bytes. This coupling is used by short-form fill and verification; the BASR offset is handled explicitly in `unchainXDirect_S390`.
- The host endianness for chain and unchain is asserted to be `VexEndnessBE`.
- `patchProfInc_S390` asserts pointer size is 8 bytes and verifies that the profile increment template still loads zero into the scratch register before patching.
- Vector amode operations require no index register (`op2->x` is register 0). `vec_amodeop` also asserts a 12-bit unsigned displacement; `vec_amodeintop` does not assert that visible range in this chunk.
- Pairwise sum vector ops assert tag-specific legal element sizes. `S390_VEC_PERM` asserts vector size 16. Several other vector operations rely on constructors or instruction selection for legal sizes.

## Risks And Failure Modes

- The chunk performs in-place code mutation. Any drift between emission, verification, and patching byte layouts can corrupt generated code or make unchaining fail at runtime.
- The xdirect short-form patch writes a 6-byte `BRCL` and fills the remaining computed patchable length with `0x00` invalid opcodes. A mismatch in patchable length would either leave stale bytes or overwrite adjacent code.
- `unchainXDirect_S390` reads the `BRCL` displacement with `*(Int *)&p[2]`; this assumes the emitted instruction encoding and host access behavior match the surrounding s390 backend assumptions.
- `chainXDirect_S390` calculates branch displacement from byte pointers and divides by two. Odd byte deltas should not happen for valid instruction addresses, but the code does not separately assert alignment.
- The static `shortCTR` is intentionally not thread-safe. Concurrent patching could make the short-vs-long decision nondeterministic.
- `emit_S390Instr` ignores `mode64` and `archinfo_host` in this visible chunk. If future emission depends on those inputs, missing use here would need review.
- Xindir and xassisted obtain `cond` from `insn->variant.xdirect.cond` rather than their own variant fields. This works only because the union layouts place `cond` first in all three transfer variants; it is a fragile cross-variant dependency.
- `s390_insn_xassisted_emit` has no explicit null assertion for `disp_cp_xassisted` in this chunk, unlike xindir. It relies on callers passing a valid dispatcher continuation.
- Vector floating less-than and less-or-equal cases intentionally swap operands to express "compare higher" forms. The comments mark this as an assumption; a wrong interpretation would invert comparison results.
- Unsupported vector tags or jump kinds panic instead of falling back. That is appropriate for backend internal invariants but makes instruction selector coverage critical.

## Unresolved Cross-Chunk References

- Lines before 9747 contain the start of `s390_insn_xdirect_emit`, including its assertions for slow/fast chain-me continuations, guest IA update, fast/slow entry selection, BASR emission, and the first patchable byte marker.
- The lower-level emitters and verifier helpers used throughout this chunk are mostly defined earlier in the same source file.
- The constructors for `S390_INSN_XDIRECT`, `S390_INSN_XINDIR`, `S390_INSN_XASSISTED`, `S390_INSN_EVCHECK`, `S390_INSN_PROFINC`, and vector instructions are earlier in the file; they explain which variant fields are initialized before reaching this chunk.
- Register allocation metadata for the same instruction tags is earlier in `s390_insn_get_reg_usage` and `s390_insn_map_regs`.
- The instruction selector that chooses vector tags, transfer kinds, event-check amodes, and profile increments is outside this file section.
- Runtime dispatcher contracts for `disp_cp_*`, the `S390_REGNO_TCHAIN_SCRATCH` scratch register, and the special use of `%r1`/`BASR` during xdirect chaining are only partially documented by comments in and before this chunk.
- The file ends at line 10614, so there are no later source lines for additional cleanup or definitions.
