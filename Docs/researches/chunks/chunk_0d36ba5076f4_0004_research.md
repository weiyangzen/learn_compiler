# Chunk Research: chunk_0d36ba5076f4_0004

Source path: `sources/gcc/gcc/config/i386/i386.cc`
Line range: 27570-29144

## Scope Overview

This chunk is the tail of `i386.cc`. It starts inside the final branch of `extract_base_offset_in_addr`, then defines several x86 target hooks and helper APIs for move-multiple validation, math optab policy, address-space null validity, libfunc setup, excess precision, `_BitInt` layout, C++ constructor/destructor ABI adjustment, push rounding, HWASAN/LAM memory tagging, APX CCMP availability, mode bit-transfer safety, red-zone clobber modeling, target-specific RTL selftests, the large `TARGET_*` hook override table, libc/libm capability hooks, Darwin-specific copy restrictions, shrink-wrap separate component hooks, `targetm`, and the generated GT include.

The code here is mostly glue between GCC middle-end target hooks and x86-specific implementation functions defined earlier in the same file or in related x86 backend files. The only larger new implementation cluster in this chunk is the shrink-wrap separate component logic at the end.

## APIs and Entry Points

### Move-Multiple Address Validation

- Continuation of `extract_base_offset_in_addr(rtx mem, rtx *base, rtx *symbase, rtx *offset)` at lines 27570-27580.
  - The visible branch recognizes an address split where `addr` supplies the register/base part and `addend` is a `PLUS` containing a symbolic base and integer offset.
  - It writes `*base`, `*symbase`, and `*offset`, then returns `true`; all other unmatched visible paths end with `false`.
  - The function signature and earlier address forms are outside this chunk, so the full accepted address grammar is a cross-chunk dependency.

- `ix86_operands_ok_for_move_multiple(rtx *operands, bool load, machine_mode mode)` at lines 27586-27632.
  - Used by SSE patterns in `config/i386/sse.md` to decide whether two consecutive scalar memory operations can be represented as a move-multiple operation.
  - Interprets operand layout differently for loads and stores:
    - load: registers are operands 0 and 2; memories are operands 1 and 3.
    - store: memories are operands 0 and 2; registers are operands 1 and 3.
  - Requires both register operands to be hard/pseudo register RTX and to have the same `REGNO`.
  - Calls `extract_base_offset_in_addr` for both memory operands, requires equal base and symbolic-base components with `rtx_equal_p`, and then requires `offset_1 + GET_MODE_SIZE(mode) == offset_2`.
  - Assumes `offset_*` are `CONST_INT` because it immediately calls `INTVAL`; that assumption is enforced by the helper.

### Target Hook Implementations Before the Hook Table

- `ix86_optab_supported_p(int op, machine_mode mode1, machine_mode, optimization_type opt_type)` at lines 27636-27680.
  - Implements `TARGET_OPTAB_SUPPORTED_P`.
  - Makes several libm-like optabs speed-only: asin, acos, log1p, exp variants, ldexp/scalb, round, and lround.
  - For `rint`, SSE float modes without trapping math, without SSE4.1, and excluding `HFmode` are speed-only; other cases are always supported.
  - For floor/ceil/btrunc, SSE4.1 SSE math or `HFmode` is always supported; otherwise speed-only.
  - `rsqrt_optab` is speed-only and additionally gated by `use_rsqrt_p(mode1)`.

- `ix86_addr_space_zero_address_valid(addr_space_t as)` at lines 27700-27704.
  - Implements segmented address-space behavior: address zero is valid for non-generic address spaces, because `%fs`/`%gs` segment bases can make offset 0 meaningful.

- `ix86_init_libfuncs()` at lines 27706-27723.
  - Implements `TARGET_INIT_LIBFUNCS`.
  - Registers signed and unsigned divmod libfuncs as `__divmodti4`/`__udivmodti4` on 64-bit targets and `__divmoddi4`/`__udivmoddi4` on 32-bit targets.
  - On Mach-O, also calls `darwin_rename_builtins()`.

- `ix86_get_excess_precision(enum excess_precision_type type)` at lines 27731-27779.
  - Implements `TARGET_C_EXCESS_PRECISION`.
  - `FAST` promotes to float16 if AVX512-FP16 is enabled, otherwise to float.
  - `STANDARD` and `IMPLICIT` choose float16 for AVX512-FP16 plus SSE math, float when no x87 is available, long double for x87-only, float for SSE2-only, and otherwise either float (`STANDARD`) or unpredictable (`IMPLICIT`).
  - `FLOAT16` rejects incompatible x87-only math with a diagnostic and returns float16 promotion.
  - The logic depends on global target flags such as `TARGET_AVX512FP16`, `TARGET_SSE_MATH`, `TARGET_80387`, `TARGET_MIX_SSE_I387`, and `TARGET_SSE2`.

- `ix86_bitint_type_info(int n, struct bitint_info *info)` at lines 27782-27797.
  - Implements `_BitInt(N)` layout support via `TARGET_C_BITINT_TYPE_INFO`.
  - Chooses `QImode` for `n <= 8`, `HImode` for `n <= 16`, `SImode` for `n <= 32` and for wide bitints on 32-bit targets, otherwise `DImode`.
  - Sets ABI limb mode equal to storage limb mode, little-endian limb ordering, undefined extension bits, and returns `true` for all widths.

- `ix86_c_mode_for_floating_type(enum tree_index ti)` at lines 27803-27810.
  - Implements `TARGET_C_MODE_FOR_FLOATING_TYPE`.
  - Overrides only `TI_LONG_DOUBLE_TYPE`, mapping long double to `DFmode`, `TFmode`, or `XFmode` based on target long-double size flags.
  - Delegates all other floating types to `default_mode_for_floating_type`.

- `ix86_cxx_adjust_cdtor_callabi_fntype(tree fntype)` at lines 27813-27824.
  - Implements `TARGET_CXX_ADJUST_CDTOR_CALLABI_FNTYPE`.
  - Leaves function types unchanged on 64-bit targets, with `-mrtd`, or for non-MS ABI types.
  - For 32-bit MS ABI constructor/destructor calls, prepends a `thiscall` type attribute and returns a type-attribute variant.

- `ix86_push_rounding(poly_int64 bytes)` at lines 27833-27837.
  - Implements `PUSH_ROUNDING`.
  - Rounds all stack pushes up to `UNITS_PER_WORD` so CFI stack adjustments remain word-aligned even though 386 has narrower push forms.

### HWASAN/LAM Memory Tagging

- `IX86_HWASAN_SHIFT` and `IX86_HWASAN_TAG_SIZE` at lines 27841-27846.
  - Encode LAM mode policy: LAM_U48 uses 8 tag bits starting at bit 48; LAM_U57 uses 6 tag bits starting at bit 57; no LAM yields zero.

- `ix86_memtag_can_tag_addresses()` at lines 27849-27853.
  - Implements `TARGET_MEMTAG_CAN_TAG_ADDRESSES`.
  - Allows address tagging only when a LAM mode is selected and the target ABI is LP64.

- `ix86_memtag_tag_bitsize()` at lines 27856-27860.
  - Returns the current tag size from the macro above.

- `ix86_memtag_set_tag(rtx untagged, rtx tag, rtx target)` at lines 27863-27881.
  - For LAM_U57, masks a QImode tag down to the available 6 bits because generic random-tag insertion may produce larger values.
  - Shifts the tag left by the LAM metadata shift using `expand_simple_binop(Pmode, ASHIFT, ...)`.
  - ORs the shifted tag into `untagged`, optionally into `target`, and returns the resulting pointer RTX.

- `ix86_memtag_extract_tag(rtx tagged_pointer, rtx target)` at lines 27884-27903.
  - Logical-right-shifts the pointer by the LAM tag shift.
  - Returns a fresh QImode register.
  - For LAM_U57, masks off bit 63; otherwise moves the low QImode part of the shifted value.

- `ix86_memtag_untagged_pointer(rtx tagged_pointer, rtx target)` at lines 27906-27918.
  - Builds an integer mask preserving address bits below the LAM tag field and preserving bit 63.
  - ANDs the tagged pointer with that mask and asserts expansion succeeded.

- `ix86_memtag_add_tag(rtx base, poly_int64 offset, unsigned char tag_offset)` at lines 27921-27942.
  - Extracts the base tag and untagged base address.
  - Adds `tag_offset` to the tag, masks it, installs the new tag into the untagged address, and returns `tagged_addr + offset`.
  - Uses QImode temporaries for tags and Pmode temporaries for addresses.
  - Risk: the mask immediate is derived from `IX86_HWASAN_SHIFT`, not `IX86_HWASAN_TAG_SIZE`. Because the value is later passed through `gen_int_mode(..., QImode)`, this effectively becomes a low-byte mask for the supported shifts, but the expression is non-obvious and depends on truncation semantics.

### Miscellaneous Target Hooks

- `ix86_have_ccmp()` at lines 27945-27949.
  - Implements `TARGET_HAVE_CCMP` by returning `TARGET_APX_CCMP`.

- `ix86_mode_can_transfer_bits(machine_mode mode)` at lines 27952-27968.
  - Implements `TARGET_MODE_CAN_TRANSFER_BITS`.
  - Rejects bit-preserving transfers for SF/DF inner float modes when x87 math is in use, because x87 loads can normalize values.
  - Allows all other modes.

- `ix86_redzone_clobber()` at lines 27971-27983.
  - Implements `TARGET_REDZONE_CLOBBER`.
  - Records that an asm red-zone clobber was seen in `cfun->machine->asm_redzone_clobber_seen`.
  - If the function uses the red zone, returns a BLKmode memory reference to `[rsp - RED_ZONE_SIZE, rsp)` and annotates its size.
  - Otherwise returns `NULL_RTX`.

### Target-Specific Selftests

All selftests are compiled only under `CHECKING_P` and live in namespace `selftest` at lines 27987-28245.

- `ix86_test_dumping_hard_regs()` checks compact RTL dump names for hard registers `ax` and `dx`.
- `ix86_test_dumping_memory_blockage()` builds `gen_memory_blockage()`, preprocesses reuse IDs with `rtx_reuse_manager`, and verifies repeated scratch printing when `Pmode == DImode`.
- `ix86_test_loading_dump_fragment_1()` loads `x86_64/copy-hard-reg-into-frame.rtl` and validates parsing of a SET from hard reg 5 into frame memory, including `/c`, alias set, `MEM_EXPR`, offset, size, and alignment metadata.
- `ix86_test_loading_call_insn()` requires SSE, loads `x86_64/call-insn.rtl`, and validates a `CALL_INSN`, jump flag, REG notes, EH note, and call function usage containing `xmm0`.
- `ix86_test_loading_full_dump()` loads `x86_64/times-two.rtl` and validates function name, several instruction UIDs, and `crtl->return_rtx`.
- `ix86_test_loading_unspec()` loads `x86_64/unspec.rtl`, verifies an `UNSPEC_MEMORY_BLOCKAGE` with shared scratch identity, successful recognition, then verifies an `UNSPEC_VOLATILE` `UNSPECV_RDTSCP`.
- `ix86_run_selftests()` calls all tests and is wired to `TARGET_RUN_TARGET_SELFTESTS` later in the hook table.

These tests depend on GCC's RTL dump/load test harness and on target-specific dump files under the selftest data tree.

### Target Hook Table and Small Late Hooks

- `ix86_attribute_table` at lines 28247-28250 exposes `ix86_gnu_attribute_table`.
- Lines 28252-28852 override a large set of `TARGET_*` macros before `TARGET_INITIALIZER`.
  - Many hooks point to functions defined outside this chunk: ABI classification, address legalization, builtins, vectorization, scheduler, costs, varargs, reload, register allocation, frame layout, options, OpenMP SIMD clone handling, mode switching, and sanitizer support.
  - Hooks implemented in this chunk and wired here include excess precision, `_BitInt` type info, floating type mode selection, C++ cdtor ABI adjustment, optab support, address-space zero validity, libfunc initialization, memory tagging, APX CCMP availability, mode bit-transfer safety, and red-zone clobbering.
  - Conditional hooks include Mach-O, TLS, dllimport, and subtarget overrides.

- `ix86_libc_has_fast_function(int fcode)` at lines 28854-28865.
  - Implements `TARGET_LIBC_HAS_FAST_FUNCTION`.
  - Under `OPTION_GLIBC`, returns true only for `BUILT_IN_MEMPCPY`; otherwise false.

- `ix86_libm_function_max_error(unsigned cfn, machine_mode mode, bool boundary_p)` at lines 28870-28917.
  - Implements `TARGET_LIBM_FUNCTION_MAX_ERROR`.
  - For glibc targets, combines scalar libm error from `glibc_linux_libm_function_max_error` with a vector-libm estimate for fast-math sin/cos.
  - Enables the libmvec path only when trapping math is off, unsafe finite no-signed-zero no-errno fast-math conditions hold.
  - For non-boundary sin/cos vector calls, returns `~0U` under `flag_rounding_math` because libmvec is considered unusable for non-default rounding; otherwise treats libmvec as up to 4 ulps.
  - Non-glibc targets delegate to `default_libm_function_max_error`.

- `ix86_cannot_copy_insn_p(rtx_insn *insn)` at lines 28922-28943, Mach-O only.
  - Implements `TARGET_CANNOT_COPY_INSN_P`.
  - On 64-bit Mach-O, allows copying.
  - On 32-bit Mach-O, rejects copying a single-set instruction whose source is `UNSPEC_SET_GOT`.

- Lines 28945-28951 wire selftests under `CHECKING_P` and set `TARGET_DOCUMENTATION_NAME` to `"x86"`.

### Shrink-Wrap Separate Component Hooks

- `ix86_get_separate_components()` at lines 28953-29028.
  - Implements `TARGET_SHRINK_WRAP_GET_SEPARATE_COMPONENTS`.
  - Allocates an `sbitmap` over all hard registers and initially clears it.
  - Reads `cfun->machine` frame state, using `frame.stack_pointer_offset` and `frame.sse_reg_save_offset` to estimate stack allocation.
  - Returns an empty bitmap when separate shrink wrapping is incompatible with:
    - APX PPX, except when `crtl->calls_eh_return` is true.
    - non-normal function types.
    - SEH.
    - dynamic stack realignment.
    - MS-to-SysV call thunks.
    - cases where `save_regs_using_push_pop(to_allocate)` says MOV-based saves are not allowed.
  - Iterates all hard registers and marks saved general registers when their save offset fits a signed 16-bit displacement.
  - Clears hard frame pointer, DRAP, and PIC offset table registers because those have special frame/addressing roles.

- `ix86_components_for_bb(basic_block bb)` at lines 29030-29058.
  - Implements `TARGET_SHRINK_WRAP_COMPONENTS_FOR_BB`.
  - Builds a bitmap of hard registers used by a basic block.
  - Considers dataflow live-in, gen, and kill sets.
  - Scans calls in the block, aggregates callee ABIs with `function_abi_aggregator`, and includes any extra caller-save registers for those callees relative to `*crtl->abi`.
  - Ignores fixed registers.

- `ix86_disqualify_components(sbitmap, edge, sbitmap, bool)` at lines 29060-29065.
  - Implements `TARGET_SHRINK_WRAP_DISQUALIFY_COMPONENTS` as a no-op for x86.

- `ix86_emit_prologue_components(sbitmap components)` at lines 29067-29083.
  - Implements `TARGET_SHRINK_WRAP_EMIT_PROLOGUE_COMPONENTS`.
  - Computes the first CFA save offset from `reg_save_offset + fs.sp_offset - stack_pointer_offset`.
  - Iterates saved general registers in the same order as `ix86_get_separate_components`.
  - For selected components, emits MOV-based saves with `ix86_emit_save_reg_using_mov(word_mode, regno, cfa_offset)`.
  - Decrements `cfa_offset` by `UNITS_PER_WORD` for each save-reg slot considered.

- `ix86_emit_epilogue_components(sbitmap components)` at lines 29085-29112.
  - Implements `TARGET_SHRINK_WRAP_EMIT_EPILOGUE_COMPONENTS`.
  - Recomputes the same CFA offset walk.
  - For selected components, creates a hard-reg RTX, chooses a base address with `choose_baseaddr(cfa_offset, NULL)`, wraps it in frame memory, emits a move from memory to the register, marks the instruction frame-related, and adds `REG_CFA_RESTORE`.

- `ix86_set_handled_components(sbitmap components)` at lines 29114-29125.
  - Implements `TARGET_SHRINK_WRAP_SET_HANDLED_COMPONENTS`.
  - For every handled register, sets `cfun->machine->reg_is_wrapped_separately[regno]`, forces fast prologue/epilogue, and records that frame saves use MOV.

- Lines 29127-29140 wire all shrink-wrap hooks.
- `struct gcc_target targetm = TARGET_INITIALIZER;` at line 29142 materializes the fully overridden target hook table.
- `#include "gt-i386.h"` at line 29144 includes generated garbage-collection metadata.

## Control Flow Notes

- The chunk follows the usual GCC backend pattern: define hook functions, override `TARGET_*` macros, then instantiate `targetm`.
- Memory-tagging helpers form a small call graph:
  - `ix86_memtag_add_tag` calls `ix86_memtag_extract_tag`, `ix86_memtag_untagged_pointer`, and `ix86_memtag_set_tag`.
  - All helpers rely on `ix86_lam_type`, Pmode, QImode, and RTL expansion/emission routines.
- The selftest driver `ix86_run_selftests` is only reachable when `CHECKING_P` and only after the hook table maps `TARGET_RUN_TARGET_SELFTESTS`.
- The shrink-wrap hooks share an invariant: register enumeration and CFA offset stepping must match between candidate selection, prologue save emission, and epilogue restore emission. A mismatch would restore from the wrong frame slot.
- `ix86_components_for_bb` reports used components, while `ix86_get_separate_components` reports candidate components. GCC's generic shrink-wrap framework intersects and routes these bitmaps; this chunk supplies no extra edge disqualification.

## State and Data Mutated

- `ix86_init_libfuncs` mutates optab libfunc mappings.
- `ix86_get_excess_precision` can emit a diagnostic for incompatible float16 excess precision settings.
- `ix86_cxx_adjust_cdtor_callabi_fntype` constructs a new attributed function type variant.
- Memory tagging helpers emit RTL instructions and allocate temporary registers.
- `ix86_redzone_clobber` sets `cfun->machine->asm_redzone_clobber_seen`.
- Selftests mutate current RTL stream/test function state while loading test dumps.
- Hook macro overrides affect the final global `targetm`.
- `ix86_set_handled_components` mutates `cfun->machine->reg_is_wrapped_separately`, `use_fast_prologue_epilogue`, and `frame.save_regs_using_mov`.

## Dependencies

- GCC RTL APIs: `rtx`, `rtx_insn`, `GET_CODE`, `GET_MODE`, `XEXP`, `XVECEXP`, `SET_SRC`, `SET_DEST`, `REGNO`, `MEM_*`, `emit_insn`, `emit_move_insn`, `expand_simple_binop`, `gen_*`, `plus_constant`, and frame-related notes.
- GCC target state: `TARGET_*` feature macros, `ix86_lam_type`, `ix86_fpmath`, `cfun`, `crtl`, `frame_pointer_needed`, `pic_offset_table_rtx`, `fixed_regs`, and ABI descriptors.
- GCC dataflow and shrink-wrap infrastructure: `sbitmap`, `bitmap_*`, `DF_LIVE_IN`, `DF_LIVE_BB_INFO`, `FOR_BB_INSNS`, `function_abi_aggregator`, and target shrink-wrap hooks.
- x86 backend helpers outside this chunk: frame layout, save-reg decisions, register classes, ABI helpers, vectorization hooks, builtins, costs, mode switching, sanitizer hooks, and many functions referenced by the hook table.
- Subtarget conditionals: `TARGET_MACHO`, `TARGET_DLLIMPORT_DECL_ATTRIBUTES`, `SUBTARGET_ENCODE_SECTION_INFO`, `SUBTARGET_INSERT_ATTRIBUTES`, `HAVE_AS_TLS`, `OPTION_GLIBC`, and `ASM_QUAD`.
- Selftest infrastructure and dump fixtures: `rtl_dump_test`, `locate_file`, `ASSERT_*`, and target-specific `.rtl` files.

## Risks and Edge Cases

- The chunk begins mid-function, so the exact accepted address forms for `extract_base_offset_in_addr` are not fully visible here. `ix86_operands_ok_for_move_multiple` depends on that helper guaranteeing integer offsets.
- `ix86_operands_ok_for_move_multiple` only accepts increasing adjacent memory addresses and same register number. It will reject semantically adjacent reversed pairs or forms the helper cannot decompose.
- Excess-precision behavior is sensitive to combinations of x87, SSE math, SSE2, AVX512-FP16, and mixed math flags. Changing these conditions can affect C `FLT_EVAL_METHOD` and standards-mode diagnostics.
- LAM/HWASAN pointer masks depend on host-wide integer shifts and Pmode width. These functions are gated by LP64 at the target hook level, but helper misuse outside the hook path would be risky.
- `ix86_memtag_set_tag` modifies the incoming `tag` RTX in place for LAM_U57 by emitting an `andqi3` into it. Callers must pass a writable register-like tag.
- `ix86_memtag_add_tag` uses a shift-derived mask truncated to QImode; that works by mode truncation but is subtle.
- `ix86_libm_function_max_error` deliberately returns `~0U` for glibc libmvec sin/cos under rounding math, which should prevent unsafe vector substitutions; missing a relevant function code would understate libmvec risk.
- Shrink-wrap separate saves are disabled for several ABI/frame cases. Any new ABI mode, prologue strategy, or special register role must be reflected in these guards or in the registers cleared from the candidate bitmap.
- The shrink-wrap candidate offset range check uses the running `offset` from `stack_pointer_offset`; prologue/epilogue emission uses a CFA offset computed from different frame fields. Correctness depends on the frame layout functions maintaining consistent save order and offsets.
- The selftests assume particular target register names, fixture contents, and in one case `Pmode == DImode`; they are intentionally target-specific and mostly guarded by `CHECKING_P`/`TARGET_SSE`.

## Unresolved Cross-Chunk References

- Full definition and earlier branches of `extract_base_offset_in_addr` start before line 27570.
- Most functions named in the `TARGET_*` hook table are defined earlier in `i386.cc` or in related x86 backend files and are not described here beyond their hook wiring.
- Frame layout details used by shrink wrapping are defined outside this chunk, including `ix86_save_reg`, `save_regs_using_push_pop`, `ix86_emit_save_reg_using_mov`, `choose_baseaddr`, and the layout of `machine_function::frame`/`fs`.
- LAM option parsing and the definition of `ix86_lam_type`/`lam_u48`/`lam_u57` are outside this chunk.
- The SSE move-multiple patterns that call `ix86_operands_ok_for_move_multiple` are in `sources/gcc/gcc/config/i386/sse.md`.
- The generated `gt-i386.h` content included at the end is not visible in the source file.
