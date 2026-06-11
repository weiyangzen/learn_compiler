## `sources/binutils-gdb/gdb/arch-utils.c`
- Purpose: central fallback/utility implementation for `gdbarch`; supplies default hooks, architecture/endianness selection commands, arch registry/cache management, and current-arch resolution.
- Important symbols: many `default_*`/`generic_*` hooks, `choose_architecture_for_target`, `gdbarch_update_p`, `gdbarch_find_by_info`, `initialize_current_architecture`, `gdbarch_register`, `core_file_exec_context::environment`, `gdbarch_debug`.
- Dependencies/integration: ties together BFD arch info, target descriptions, inferiors/program spaces, CLI `set/show architecture|endian`, generated `gdbarch-gen.c`, and observer notification `new_architecture`.
- Risks: many defaults are permissive no-ops (`true`/`false`/identity) and silently rely on target overrides; global mutable state (`target_architecture_user`, byte order, registration lists, MRU caches) is process-wide and order-sensitive.
- Study notes: this is the control plane for dynamic arch selection; architecture-specific code plugs in through `gdbarch_register` and selectively overrides the defaults declared in `arch-utils.h`.

## `sources/binutils-gdb/gdb/arch-utils.h`
- Purpose: public declarations/templates for architecture utility helpers and default `gdbarch` method implementations.
- Important symbols: `bp_manipulation`/`bp_manipulation_endian` templates for breakpoint-kind helpers, `core_file_exec_context`, declarations for almost all `default_*`/`generic_*` functions, selection helpers (`selected_byte_order`, `selected_architecture_name`).
- Dependencies/integration: depends on `gdbarch.h`, `gdbsupport/environ.h`, `filenames.h`; consumed by target-dependent code to reuse standard hook behavior.
- Risks: API surface is broad and loosely typed around conventions; several declarations expose legacy behavior or “default success” semantics that can hide missing target support.
- Study notes: header is the map for which `gdbarch` hooks have reusable defaults versus which targets are expected to specialize.

## `sources/binutils-gdb/gdb/arch/aarch32.c`
- Purpose: builds an AArch32 target description by composing generated feature fragments.
- Important symbols: `aarch32_create_target_description(bool tls)`, `create_feature_arm_arm_core`, `create_feature_arm_arm_vfpv3`, optional `create_feature_arm_arm_tls`, blank `"org.gnu.gdb.arm.neon"` feature creation.
- Dependencies/integration: includes generated XML-derived feature C files; integrates with target-description consumers rather than full `gdbarch` logic.
- Risks: NEON is represented as an empty feature here, so consumers must not assume register materialization from its presence alone.
- Study notes: this is a minimal descriptor builder, not an instruction/ABI implementation.

## `sources/binutils-gdb/gdb/arch/aarch32.h`
- Purpose: declaration-only header for the AArch32 target-description builder.
- Important symbols: `aarch32_create_target_description(bool tls)`.
- Dependencies/integration: uses `target_desc_up` from `gdbsupport/tdesc.h`.
- Risks: none in-file beyond thin API surface.
- Study notes: pairs directly with `aarch32.c`; no extra architecture constants live here.

## `sources/binutils-gdb/gdb/arch/aarch64-fpmr-linux.h`
- Purpose: Linux-specific constant for AArch64 Floating Point Mode Register capability detection.
- Important symbols: `AARCH64_HWCAP2_FPMR`.
- Dependencies/integration: intended for auxv/HWCAP2 feature probing.
- Risks: hard-coded bit positions must stay aligned with kernel ABI.
- Study notes: tiny ABI shim header.

## `sources/binutils-gdb/gdb/arch/aarch64-gcs-linux.h`
- Purpose: Linux ABI constants for AArch64 Guarded Control Stack support.
- Important symbols: `AARCH64_HWCAP_GCS`, `AARCH64_SEGV_CPERR`, shadow-stack `prctl` flags, `AARCH64_LINUX_SIZEOF_GCS_REGSET`.
- Dependencies/integration: feeds Linux feature detection, signal interpretation, regset parsing, and shadow-stack control.
- Risks: these values are ABI-critical; a mismatch would corrupt regset decoding or mis-handle fault/status bits.
- Study notes: complements generic GCS support with Linux-only numbers.

## `sources/binutils-gdb/gdb/arch/aarch64-insn.c`
- Purpose: AArch64 instruction decoder/emitter helpers focused on PC-relative relocation and simple load/store synthesis.
- Important symbols: decoders `aarch64_decode_{adr,b,bcond,cb,tb,ldr_literal}`, dispatcher `aarch64_relocate_instruction`, emitters `aarch64_emit_insn` and `aarch64_emit_load_store`, global `aarch64_debug`.
- Dependencies/integration: uses macros/types from `aarch64-insn.h`; visitor pattern lets displaced stepping/jump-pad code react per opcode class.
- Risks: decoding is pattern/mask based and intentionally partial; unsupported operand forms or bad immediates fall through to `others`, so callers must handle incompleteness safely.
- Study notes: the relocation visitor is the key abstraction; this file is about rewriting control-flow-sensitive instructions, not full disassembly.

## `sources/binutils-gdb/gdb/arch/aarch64-insn.h`
- Purpose: shared opcode constants, bitfield macros, operand structs, visitor API, and emit macros for AArch64 instruction manipulation.
- Important symbols: `aarch64_opcodes`, `aarch64_register`, `aarch64_memory_operand`, `aarch64_insn_visitor`, macros like `ENCODE`, `emit_b`, `emit_cb`, `emit_ldr`, `emit_tb`, `IS_BTI`.
- Dependencies/integration: consumed by relocation/jump-pad/prologue-analysis code; relies on debug printing helpers and `CORE_ADDR`.
- Risks: macro-heavy interface has little validation; callers must ensure immediate ranges/alignment (`can_encode_int32`, comments) before emitting.
- Study notes: this header defines the mini-DSL for constructing and classifying AArch64 instructions inside GDB.

## `sources/binutils-gdb/gdb/arch/aarch64-mte-linux.c`
- Purpose: pack/unpack AArch64 MTE allocation tags between one-tag-per-byte and packed two-tags-per-byte Linux formats.
- Important symbols: `aarch64_mte_pack_tags`, `aarch64_mte_unpack_tags`.
- Dependencies/integration: operates on `gdb::byte_vector`; likely used around Linux ptrace/regset/memory-tag transport.
- Risks: `skip_first` in unpacking deliberately discards the first unpacked nibble position; consumers must match kernel layout exactly or tag alignment will shift.
- Study notes: purely data-layout conversion, no address/tag semantics here.

## `sources/binutils-gdb/gdb/arch/aarch64-mte-linux.h`
- Purpose: Linux-specific MTE constants plus pack/unpack declarations.
- Important symbols: `AARCH64_HWCAP2_MTE`, `AARCH64_LINUX_SIZEOF_MTE_REGSET`, `AARCH64_SEGV_MTEAERR`, `AARCH64_SEGV_MTESERR`.
- Dependencies/integration: connects auxv/signal/regset ABI to the tag-packing helpers.
- Risks: constant correctness is ABI-sensitive.
- Study notes: this header separates Linux transport/fault details from generic MTE logic in `aarch64-mte.h`.

## `sources/binutils-gdb/gdb/arch/aarch64-mte.c`
- Purpose: generic AArch64 MTE helpers for granule counting and logical tag insertion/extraction in addresses.
- Important symbols: `aarch64_mte_get_tag_granules`, `aarch64_mte_make_ltag_bits`, `aarch64_mte_make_ltag`, `aarch64_mte_set_ltag`, `aarch64_mte_get_ltag`.
- Dependencies/integration: depends on constants from `aarch64-mte.h`; used by higher-level tagged-address and memory-tag features.
- Risks: arithmetic assumes non-overflowing `addr + len - 1`; correctness depends on caller using valid 64-bit tagged-address conventions.
- Study notes: this file is about logical top-byte tags, not packed storage tags.

## `sources/binutils-gdb/gdb/arch/aarch64-mte.h`
- Purpose: generic MTE constants and function declarations.
- Important symbols: `AARCH64_MTE_GRANULE_SIZE`, `AARCH64_MTE_TAG_BIT_SIZE`, `AARCH64_MTE_LOGICAL_TAG_START_BIT`, `AARCH64_MTE_LOGICAL_MAX_VALUE`.
- Dependencies/integration: shared by generic and Linux-specific MTE helpers.
- Risks: constants encode architectural assumptions directly.
- Study notes: useful as the semantic baseline for the MTE-related helpers in this group.

## `sources/binutils-gdb/gdb/arch/aarch64-pauth-linux.h`
- Purpose: Linux-specific capability/regset constants for AArch64 pointer authentication.
- Important symbols: `AARCH64_HWCAP_PACA`, `AARCH64_LINUX_SIZEOF_PAUTH`.
- Dependencies/integration: likely used by Linux AArch64 target code when deciding whether to expose PAC masks/registers.
- Risks: again ABI bit positions and sizes are critical.
- Study notes: pairs conceptually with PAC mask handling in generic `aarch64.c`.

## `sources/binutils-gdb/gdb/arch/aarch64-scalable-linux.c`
- Purpose: detects whether dumped SVE/SSVE register state is “empty” by comparing scalable-register contents against zero.
- Important symbols: `sve_state_is_empty`.
- Dependencies/integration: uses AArch64 reg numbering/constants from `aarch64.h` and raw comparison API from `common-regcache`; relevant to core-file handling for SVE/SME.
- Risks: relies on `raw_compare(..., 0)` semantics for predicate/FFR sizes and on `V_REGISTER_SIZE` being sufficient for the fixed low portion being checked.
- Study notes: this is a heuristic/support routine for scalable-state presence, not full serialization logic.

## `sources/binutils-gdb/gdb/arch/aarch64-scalable-linux.h`
- Purpose: Linux-side constants for AArch64 scalable extensions and declaration of `sve_state_is_empty`.
- Important symbols: `SVCR_SM_BIT`, `SVCR_ZA_BIT`, `SVCR_BIT_MASK`, dummy SVE core-note size/VL constants.
- Dependencies/integration: used when interpreting core-file notes and SME/SVE mode bits.
- Risks: dummy core constants are format-sensitive; misuse would mis-detect empty state blobs.
- Study notes: header documents the convention that one of SVE/SSVE core dumps may be empty under SME.

## `sources/binutils-gdb/gdb/arch/aarch64.c`
- Purpose: generic AArch64 target-description composition and pointer-top-bit/PAC-mask helpers.
- Important symbols: `aarch64_create_target_description`, `aarch64_remove_top_bits`, `aarch64_mask_from_pac_registers`.
- Dependencies/integration: composes many generated features (`core`, `fpu`/`sve`, `pauth`, `mte`, `sme`, `tls`, `gcs`, `fpmr`); uses `sve_vl_from_vq`.
- Risks: feature interaction is order-sensitive for register numbering; PAC-mask selection deliberately chooses the “larger coverage” mask when masks differ, which is a policy choice rather than proof of correctness.
- Study notes: descriptor generation is feature-flag driven via `aarch64_features`; top-bit stripping is separate and reusable.

## `sources/binutils-gdb/gdb/arch/aarch64.h`
- Purpose: core AArch64 shared definitions: feature-key struct, hashing/equality, register numbering, vector/scalable constants, PAC/TBI masks, and API declarations.
- Important symbols: `aarch64_features`, `std::hash<aarch64_features>`, `aarch64_regnum`, PAC register macros, `AARCH64_TOP_BITS_MASK`, SVE/SME size conversion macros.
- Dependencies/integration: foundational header for AArch64 target description and scalable-feature support across GDB/gdbserver.
- Risks: `hash<aarch64_features>` masks `svq` with `0x5`, which does not preserve all allowed values and may create collisions or encode the field incorrectly; register numbering assumptions are tightly coupled to generated target descriptions.
- Study notes: this header is the ABI/schema contract for AArch64 register layout in the rest of the codebase.

## `sources/binutils-gdb/gdb/arch/amd64-linux-tdesc.c`
- Purpose: GNU/Linux x86-64 target-description cache keyed by filtered `xstate_bv` and x32 mode.
- Important symbols: `amd64_linux_read_description`, per-mode static caches, feature-mask normalization, `x86_linux_post_init_tdesc`.
- Dependencies/integration: depends on generic AMD64 builder and x86 Linux feature-mask helpers; returns borrowed `target_desc *` from static cache storage.
- Risks: cache correctness depends on masking away only irrelevant bits; any missed relevant bit causes descriptor aliasing.
- Study notes: this is a thin cache/post-init layer over `amd64_create_target_description`.

## `sources/binutils-gdb/gdb/arch/amd64-linux-tdesc.h`
- Purpose: declaration for Linux AMD64/x32 target-description lookup.
- Important symbols: `amd64_linux_read_description(uint64_t xstate_bv, bool is_x32)`.
- Dependencies/integration: consumed by Linux/x86 target code.
- Risks: none beyond narrow API.
- Study notes: header reflects that x32 shares most logic with amd64 and is distinguished at lookup time.

## `sources/binutils-gdb/gdb/arch/amd64.c`
- Purpose: builds AMD64/x32 target descriptions from xstate feature bits and environment toggles.
- Important symbols: `amd64_create_target_description`, optional features for AVX, AVX512, PKRU, CET shadow stack, Linux, and segment regs.
- Dependencies/integration: composes generated i386-family feature fragments; sets architecture string to `"i386:x86-64"` or `"i386:x64-32"` and Linux OSABI when requested.
- Risks: register numbering/order depends on exact feature inclusion sequence; callers must pass consistent `xstate_bv` semantics.
- Study notes: x32 is modeled as a variant target description here rather than separate architecture code.

## `sources/binutils-gdb/gdb/arch/amd64.h`
- Purpose: declaration for the generic AMD64/x32 target-description builder.
- Important symbols: `amd64_create_target_description`.
- Dependencies/integration: uses `target_desc_up`; shared by Linux and possibly remote/gdbserver paths.
- Risks: none in-file.
- Study notes: the toggles (`is_x32`, `is_linux`, `segments`) mirror the compositional structure in `amd64.c`.

## `sources/binutils-gdb/gdb/arch/arc.c`
- Purpose: ARC target-description creation and, in GDB builds, cache lookup keyed by architectural feature set.
- Important symbols: `arc_create_target_description`, `arc_lookup_target_description`, `arc_arch_features_hasher`, static `arc_tdesc_cache`.
- Dependencies/integration: consumes generated ARCv1/ARCv2 feature fragments; architecture name strings must match BFD CPU names.
- Risks: unsupported `(isa, reg_size)` combinations hard-assert; cache key quality depends on `arc_arch_features::hash()` and equality.
- Study notes: code is split by `GDBSERVER` so gdbserver gets direct creation while GDB caches descriptors.

## `sources/binutils-gdb/gdb/arch/arc.h`
- Purpose: ARC shared feature-key struct and API for target-description creation/lookup.
- Important symbols: `arc_isa`, `arc_arch_features`, `hash()`, conditional API split for `GDBSERVER`.
- Dependencies/integration: used as the cache key in `arc.c`.
- Risks: comments mention `reg_size` values 4 and 8, but `arc.c` only handles 4-byte variants in visible code; 8-byte inputs would assert.
- Study notes: simple value-object design with immutable fields and explicit equality.

## `sources/binutils-gdb/gdb/arch/arm-get-next-pcs.c`
- Purpose: shared ARM/Thumb software single-step engine computing possible successor PCs, including special handling for atomic LDREX/STREX sequences and Thumb IT blocks.
- Important symbols: constructor `arm_get_next_pcs_ctor`, atomic-sequence scanners, `thumb_get_next_pcs_raw`, `arm_get_next_pcs_raw`, top-level `arm_get_next_pcs`.
- Dependencies/integration: relies heavily on helpers/macros from `arm.h`, register access from `common-regcache`, and target-provided ops (`read_mem_uint`, `syscall_next_pc`, `addr_bits_remove`, `is_thumb`, optional `fixup`).
- Risks: logic is heuristic and incomplete by design; if sequence recognition misses a PC-changing instruction or kernel helper quirk, single-step correctness can fail. Many assumptions are hard-coded: max atomic-sequence length 16, at most one conditional branch, no IT-block atomic support.
- Study notes: this is core control-flow prediction code for ARM software stepping; the separation between raw computation and `fixup` hooks is important.

## `sources/binutils-gdb/gdb/arch/arm-get-next-pcs.h`
- Purpose: interface and context object for ARM next-PC computation.
- Important symbols: `arm_get_next_pcs_ops`, `arm_get_next_pcs`, `arm_get_next_pcs_ctor`, `arm_get_next_pcs` context fields.
- Dependencies/integration: callers provide target-specific memory/state operations and optional PC fixup policy.
- Risks: function-pointer contract is low-level; inconsistent `byte_order`/`byte_order_for_code` or `is_thumb` behavior will invalidate all downstream stepping logic.
- Study notes: this header makes the step engine portable across GDB/gdbserver/Linux variants.

## `sources/binutils-gdb/gdb/arch/arm-linux.c`
- Purpose: ARM GNU/Linux-specific helpers for signal-frame PC recovery and next-PC fixups for unreadable high-page kernel helper trampolines.
- Important symbols: `arm_linux_sigreturn_next_pc_offset`, `arm_linux_get_next_pcs_fixup`.
- Dependencies/integration: uses stack-layout constants from `arm-linux.h`, ARM decoding helpers/macros from `arm.h`, and plugs into `arm_get_next_pcs_ops::fixup`.
- Risks: signal-frame layout detection is partly heuristic and version-sensitive; high-page helper handling assumes helper calls behave like functions returning via LR.
- Study notes: this is a Linux-specific patch layer on top of the generic ARM stepping engine.

## `sources/binutils-gdb/gdb/arch/arm-linux.h`
- Purpose: ARM Linux ABI/layout constants and declarations for Linux-specific stepping helpers.
- Important symbols: `ARM_CPSR_GREGNUM`, signal/ucontext offsets, `ARM_NEW_SIGFRAME_MAGIC`, declarations for `arm_linux_sigreturn_next_pc_offset` and `arm_linux_get_next_pcs_fixup`.
- Dependencies/integration: documents old/new RT and non-RT signal-frame layouts used by `arm-linux.c`.
- Risks: constants are tightly tied to kernel/glibc ABI expectations; wrong offsets break sigreturn unwinding/stepping.
- Study notes: comments are valuable here because they explain why stack-layout detection is partly inferential.

## `sources/binutils-gdb/gdb/arch/arm.c`
- Purpose: generic ARM shared helpers for Thumb sizing, condition evaluation, IT-state advancement, control-flow-change detection, shifted-operand decoding, and target-description creation.
- Important symbols: `thumb_insn_size`, `condition_true`, `thumb_advance_itstate`, `{arm,thumb,thumb2}_instruction_changes_pc`, `shifted_reg_val`, `arm_create_target_description`, `arm_create_mprofile_target_description`.
- Dependencies/integration: instruction helpers feed `arm-get-next-pcs.c`; target-description builders compose generated ARM/VFP/M-profile features.
- Risks: several helpers `error()` on architecturally invalid encodings rather than returning “unknown”; target-description builders depend on exact feature ordering and limited enumerated FP/M-profile variants.
- Study notes: this file is both decoder utility library and descriptor factory, so it is more foundational than its name suggests.

## `sources/binutils-gdb/gdb/arch/arm.h`
- Purpose: main shared ARM architecture header: register numbers, breakpoint kinds, FP/M-profile enums, instruction macros, control-flow helper declarations, and target-description APIs.
- Important symbols: ARM register enums, condition constants/flags, Thumb-address macros, `BranchDest`, PAC/BTI macros, size constants, inline helpers `condition_always_true`/`insn_condition_always_true`.
- Dependencies/integration: central include for ARM stepping, unwinding, target-description, and register-layout code.
- Risks: heavy macro usage and hard-coded numbering make this an ABI contract; any mismatch with generated features or target regcache layout is high impact.
- Study notes: read together with `arm.c` and `arm-get-next-pcs.c`; this header defines the vocabulary those files operate on.

## `sources/binutils-gdb/gdb/arch/csky.c`
- Purpose: constructs the CSKY target description.
- Important symbols: `csky_create_target_description`, `create_feature_cskyv2_linux`.
- Dependencies/integration: generated feature fragment only; architecture string hard-coded to `"csky"`.
- Risks: visible code only supports one Linux-flavored feature set, so feature variation is absent here.
- Study notes: very small builder, likely intended mainly for gdbserver/remote description use.

## `sources/binutils-gdb/gdb/arch/csky.h`
- Purpose: declaration for CSKY target-description creation.
- Important symbols: `csky_create_target_description`.
- Dependencies/integration: uses `target_desc_up`.
- Risks: none in-file.
- Study notes: explicitly marked “Used for gdbserver”.

## `sources/binutils-gdb/gdb/arch/i386-linux-tdesc.c`
- Purpose: GNU/Linux i386 target-description cache keyed by normalized `xstate_bv`.
- Important symbols: `i386_linux_read_description`, static `i386_tdesc_cache`, `x86_linux_i386_xstate_bv_feature_mask`, `x86_linux_post_init_tdesc`.
- Dependencies/integration: wraps generic `i386_create_target_description` with Linux-specific post-init and caching.
- Risks: same cache-key normalization caveat as AMD64; incorrect masking would conflate distinct feature sets.
- Study notes: structurally parallel to `amd64-linux-tdesc.c`, but without x32 split.

## `sources/binutils-gdb/gdb/arch/i386-linux-tdesc.h`
- Purpose: declaration for Linux i386 target-description lookup.
- Important symbols: `i386_linux_read_description(uint64_t xstate_bv)`.
- Dependencies/integration: consumed by Linux/x86 target code.
- Risks: none in-file.
- Study notes: thin public surface over the cache builder.

## `sources/binutils-gdb/gdb/arch/i386.c`
- Purpose: builds i386 target descriptions from xstate feature bits and Linux/segments toggles.
- Important symbols: `i386_create_target_description`, optional inclusion of core/SSE/AVX/AVX512/PKRU/CET-SSP feature blocks.
- Dependencies/integration: uses generated i386 feature fragments and Linux OSABI tagging.
- Risks: builder only adds 32-bit core if `X86_XSTATE_X87` is set; callers must provide sane xstate bitmasks or base register exposure changes materially.
- Study notes: this is the 32-bit analogue of `amd64.c`, with feature composition driving register schema.

## `sources/binutils-gdb/gdb/arch/i386.h`
- Purpose: declaration for the generic i386 target-description builder.
- Important symbols: `i386_create_target_description(uint64_t xstate_bv, bool is_linux, bool segments)`.
- Dependencies/integration: shared by Linux and other x86 paths.
- Risks: none in-file.
- Study notes: mirrors the compositional knobs exposed by `i386.c`.
