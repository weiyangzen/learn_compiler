## `sources/binutils-gdb/include/longlong.h`
- Purpose: portability layer for multiword integer arithmetic used by low-level runtime and toolchain code. It defines macros for two-word add/sub, wide multiply, divide-with-remainder, and bit scans, selecting per-CPU inline asm/builtins and falling back to C.
- Important symbols/config: caller must provide `UWtype`, `UHWtype`, `UDWtype`, `W_TYPE_SIZE`, plus fixed-width aliases like `USItype`/`UDItype`; core helpers are `umul_ppmm`, `udiv_qrnnd`, `add_ssaaaa`, `sub_ddmmss`, `count_leading_zeros`, `count_trailing_zeros`, `__umulsidi3`, and fallback `__udiv_qrnnd_c`.
- Dependencies/integration: depends on GCC-style builtins/inline asm and an external `__clz_tab[256]`; some targets also depend on helper functions like `__udiv_qrnnd`, `__udiv_w_sdiv`, `__mulsi3`/`__muldi3`, `__udiv_qrnnd_16`. This is a shared ABI-sensitive header for libgcc/glibc/binutils-style low-level arithmetic.
- Risks: heavy macro use means argument side effects would be dangerous; correctness depends on exact type widths and endian/ABI assumptions; architecture branches are easy to bit-rot; several paths rely on undocumented target constraints or helper-call clobber behavior.
- Study notes: read this as a dispatch table from architecture feature macros to arithmetic primitives, then study the generic C fallbacks at the end to understand the intended semantics independent of target asm.

## `sources/binutils-gdb/include/lto-symtab.h`
- Purpose: defines the compact enum vocabulary for GCC LTO/plugin symbol-table interchange.
- Important symbols/config: `gcc_plugin_symbol_kind` encodes definition state, `gcc_plugin_symbol_visibility` visibility, `gcc_plugin_symbol_type` function vs variable, and `gcc_plugin_symbol_section_kind` default vs BSS-like placement.
- Dependencies/integration: standalone header with no structs or functions; intended to be shared across plugin/LTO boundaries where enum values must remain stable.
- Risks: ABI compatibility is entirely in the enum numeric ordering; adding/reordering values would silently break consumers.
- Study notes: this file is schema-like metadata, not behavior. Treat it as a wire-format contract.

## `sources/binutils-gdb/include/mach-o/arm.h`
- Purpose: names Mach-O ARM relocation type numbers for BFD consumers.
- Important symbols/config: relocation IDs `BFD_MACH_O_ARM_RELOC_*` and Thumb-specific `BFD_MACH_O_THUMB_RELOC_BR22`; `THUMB_32BIT_BRANCH` is marked obsolete.
- Dependencies/integration: used alongside generic Mach-O relocation parsing in BFD; values must match Mach-O object encoding.
- Risks: these numeric constants are ABI data, not internal enums; wrong values corrupt relocation interpretation.
- Study notes: pairs with `mach-o/external.h` relocation bitfield layout and `mach-o/loader.h` CPU typing.

## `sources/binutils-gdb/include/mach-o/arm64.h`
- Purpose: defines Mach-O ARM64 relocation numbers for BFD.
- Important symbols/config: covers unsigned/subtractor relocations, `BRANCH26`, page/pageoff relocations, GOT/TLVP variants, and `ADDEND`.
- Dependencies/integration: used when decoding or emitting ARM64 Mach-O fixups; complements the generic relocation record format in `external.h`.
- Risks: ARM64 relocations are semantically dense; confusing page vs pageoff or GOT vs non-GOT relocations would mis-handle linker semantics.
- Study notes: useful to map these names against Apple’s ARM64 ADRP/ADD/LDR relocation patterns.

## `sources/binutils-gdb/include/mach-o/codesign.h`
- Purpose: declares Mach-O code-signing blob magic constants and code directory layouts.
- Important symbols/config: magic constants like `BFD_MACH_O_CS_MAGIC_CODEDIRECTORY`; paired external/internal structs `mach_o_codesign_codedirectory_external_v1` and `_v1`; hash type constants `BFD_MACH_O_CS_HASH_*`.
- Dependencies/integration: external struct stores fields as raw big-endian byte arrays; internal struct is host-decoded. BFD readers likely translate between them when parsing embedded signatures.
- Risks: endianness is explicit and easy to mishandle; structs only cover v1 code directory fields visible here, so later format revisions require care.
- Study notes: view this as another on-disk schema header; the dual-struct pattern mirrors other BFD external/internal decode layers.

## `sources/binutils-gdb/include/mach-o/external.h`
- Purpose: canonical on-disk Mach-O structure declarations for BFD, using byte-array fields to avoid host layout/endian issues.
- Important symbols/config: defines external layouts and explicit sizes for headers, sections, segment commands, relocs, symbol tables, dylib metadata, dyld info, fat binaries, dyld cache headers, and many load-command payloads. Also defines relocation bit masks/shifts for LE/BE and scattered relocations.
- Dependencies/integration: central schema header for Mach-O parsing/writing; intended to be combined with constants from `loader.h`, CPU relocation headers, and format-specific decode helpers that convert byte arrays into host integers.
- Risks: size macros must stay aligned with actual struct byte counts; many fields are raw bytes, so every consumer must decode widths/endian correctly; relocation bitfield definitions are target-endian-sensitive for non-scattered relocs.
- Study notes: this is the best entry point for understanding BFD’s Mach-O wire model. Focus first on `mach_o_header_external`, section/segment commands, relocation encoding, and `nlist` layouts.

## `sources/binutils-gdb/include/mach-o/loader.h`
- Purpose: semantic constants for Mach-O headers, load commands, sections, symbols, dyld opcodes, and thread flavors.
- Important symbols/config: magic numbers and CPU/filetype enums, header flags, `bfd_mach_o_load_command_type`, section type/attribute enums, symbol `n_type`/`n_desc` bits, dyld rebase/bind/export opcodes, DATA_IN_CODE kinds, thread flavor enums.
- Dependencies/integration: pairs with `external.h` byte layouts; BFD decoders use these values after extracting integers from external structs.
- Risks: enum values are file-format ABI; some names overlap semantically (`N_DESC_DISCARDED` / `N_NO_DEAD_STRIP`, `N_WEAK_DEF` / `N_REF_TO_WEAK`) and require context-sensitive interpretation.
- Study notes: separate this file mentally into five domains: file identity, load commands, section flags, symbol flags, dyld compressed metadata.

## `sources/binutils-gdb/include/mach-o/reloc.h`
- Purpose: generic Mach-O relocation type IDs, primarily for i386/generic targets.
- Important symbols/config: `BFD_MACH_O_GENERIC_RELOC_*` plus TLV relocation.
- Dependencies/integration: complements architecture-specific relocation headers and generic relocation record format in `external.h`.
- Risks: generic vs architecture-specific relocation namespaces must not be mixed.
- Study notes: small but format-critical; keep it alongside `arm.h`, `arm64.h`, and `x86-64.h` when tracing relocation handling.

## `sources/binutils-gdb/include/mach-o/unwind.h`
- Purpose: constants and on-disk layouts for Mach-O compact unwind data in objects and final images.
- Important symbols/config: common encoding bits (`HAS_LSDA`, personality fields), x86/x86-64/arm64 encoding modes and register encodings, object entry structs `mach_o_compact_unwind_{32,64}`, image-side `mach_o_unwind_info_header`, index entries, and second-level page formats including compressed-entry extract macros.
- Dependencies/integration: used by BFD to parse `__compact_unwind` and `__unwind_info`; tied to CPU-specific unwind encoding semantics rather than DWARF CFI alone.
- Risks: these are packed bitfield protocols encoded in plain integers, so decoding mistakes are easy; CPU-specific mode constants differ subtly across x86, x86-64, and arm64.
- Study notes: start with the object-file entries, then the image header/index/page hierarchy. The regular vs compressed second-level page split is the key structural concept.

## `sources/binutils-gdb/include/mach-o/x86-64.h`
- Purpose: defines Mach-O x86-64 relocation type numbers.
- Important symbols/config: `BFD_MACH_O_X86_64_RELOC_*` covering unsigned, signed, branch, GOT, subtractor, signed addend variants, and TLV.
- Dependencies/integration: used with generic Mach-O relocation record parsing from `external.h`.
- Risks: several relocation names differ only by addend convention (`SIGNED`, `SIGNED_1`, `SIGNED_2`, `SIGNED_4`); misclassification changes relocation result semantics.
- Study notes: map these constants to common x86-64 RIP-relative instruction patterns.

## `sources/binutils-gdb/include/md5.h`
- Purpose: public MD5 context/API declaration with portability logic for choosing a 32-bit type without needing runtime configure probes.
- Important symbols/config: typedef selection for `md5_uint32` and `md5_uintptr`; `struct md5_ctx`; API functions `md5_init_ctx`, `md5_process_block`, `md5_process_bytes`, `md5_finish_ctx`, `md5_read_ctx`, `md5_stream`, `md5_buffer`; `USE_SYSTEM_MD5` passthrough mode.
- Dependencies/integration: depends on `ansidecl.h`, `stdio.h`, optional `<stdint.h>/<sys/types.h>`, and alignment macro `ATTRIBUTE_ALIGNED_ALIGNOF`. Intended as a reusable library interface.
- Risks: fallback type-detection is preprocessor-heavy and assumes no 16-bit targets; alignment requirements for result buffers are explicitly important; MD5 is cryptographically obsolete, so usage must be integrity/checksum-oriented, not security-oriented.
- Study notes: the interesting part here is the type-selection strategy for cross compilation and the separation between block-oriented and byte-stream APIs.

## `sources/binutils-gdb/include/oasys.h`
- Purpose: declares BFD-visible structures and record constants for the Oasys object/archive format.
- Important symbols/config: archive/module table structs in both host and external-byte forms, `oasys_record_enum_type`, record headers, typed record structs for data/header/symbol/section/end, relocation bit definitions, and the catch-all `oasys_record_union_type`.
- Dependencies/integration: relies on BFD types like `bfd_byte` and `file_ptr`; clearly intended for Oasys backend readers/writers that decode fixed record sizes up to 256 bytes.
- Risks: many fields are fixed-width char or byte arrays and likely format-endian specific; record sizing is implicit in struct layout and comments, so padding assumptions matter.
- Study notes: treat this as a legacy file-format schema. The archive/module metadata and the per-record union are the core pieces to understand first.

## `sources/binutils-gdb/include/objalloc.h`
- Purpose: lightweight region allocator API for append-only object construction with rollback-to-block semantics.
- Important symbols/config: opaque-ish `struct objalloc` with current pointer/space/chunk chain, `OBJALLOC_ALIGN`, `objalloc_create`, `_objalloc_alloc`, macro `objalloc_alloc`, `objalloc_free`, `objalloc_free_block`.
- Dependencies/integration: depends on `ansidecl.h` and `offsetof`; implementation is elsewhere. This is a simpler alternative to obstacks built specifically on `malloc`.
- Risks: macro allocator path is GCC-specific; callers must not inspect internals despite the struct being exposed; freeing a block invalidates all newer allocations.
- Study notes: compare with `obstack.h`: objalloc allocates whole blocks only and emphasizes predictable failure propagation instead of abort-like behavior.

## `sources/binutils-gdb/include/obstack.h`
- Purpose: GNU obstack macro API for efficiently building variable-sized objects in chunked memory with stack-like unwinding.
- Important symbols/config: `struct _obstack_chunk`, `struct obstack`, initialization macros (`obstack_init`, `obstack_begin`, `obstack_specify_allocation*`), growth/finish/free macros, alignment helpers `__BPTR_ALIGN`/`__PTR_ALIGN`, and implementation hooks `_obstack_newchunk`, `_obstack_free`, `_obstack_begin*`.
- Dependencies/integration: depends on user-supplied `obstack_chunk_alloc`/`obstack_chunk_free`, plus libc `memcpy`; GCC builds get expression-statement optimized macros, non-GCC builds use `temp` fields more heavily.
- Risks: macros evaluate arguments many times in non-GCC mode; semantics around empty objects and freeing within current chunk are subtle; binary compatibility preserved via legacy fields and interface-version logic.
- Study notes: the conceptual model is “one growable current object, older objects frozen in place.” Read `obstack_finish` and `obstack_free` closely; they define the true lifecycle.

## `sources/binutils-gdb/include/opcode/aarch64.h`
- Purpose: primary shared ABI for AArch64 opcode tables, feature modeling, operand metadata, assembly/disassembly structures, and encode/decode helpers in libopcodes/binutils.
- Important symbols/config: massive `aarch64_feature_bit` enum plus bitset macros (`AARCH64_FEATURE`, `AARCH64_ARCH_FEATURES`, merge/clear predicates); operand classes/codes/qualifiers; instruction classes and opcode enums; `struct aarch64_opcode`, `aarch64_opnd_info`, `aarch64_inst`, error/sequence structs; flag bits like `F_ALIAS`, `F_SCAN`, subclass flags, and public functions such as `aarch64_opcode_encode`, `aarch64_decode_insn`, `aarch64_print_operand`.
- Dependencies/integration: depends on `bfd.h`, `dis-asm.h`, stdint/assert/stdlib, external opcode/system-register tables, and downstream assembler/disassembler logic. This is the core contract between opcode tables, parsers, encoders, verifiers, and pretty-printers.
- Risks: highly ABI-sensitive header with many parallel enums/tables that must stay synchronized with implementation files; replication macros currently assume three 64-bit words for feature storage; many comments explicitly warn about sync requirements with table definitions elsewhere.
- Study notes: break study into layers: feature sets, operand taxonomy, opcode metadata, runtime instruction representation, then diagnostics. `struct aarch64_opcode` is the center of the design.

## `sources/binutils-gdb/include/opcode/alpha.h`
- Purpose: shared metadata schema for Alpha opcode and operand tables used by assembler/disassembler components.
- Important symbols/config: `struct alpha_opcode`, `alpha_opcodes[]`, CPU availability flags `AXP_OPCODE_*`, `AXP_OP` opcode extractor; `struct alpha_operand`, `alpha_operands[]`, operand syntax/type flags like `AXP_OPERAND_IR`, `RELATIVE`, `SIGNED`, optional-default flags; register number constants.
- Dependencies/integration: consumers use the tables plus optional insert/extract callbacks to encode/decode instruction operands and print syntax.
- Risks: table-driven decoding assumes stable operand indices and flag meanings; callback-based insertion/extraction means correctness is split between data tables and custom code.
- Study notes: this is a classic libopcodes design: a compact opcode table plus a reusable operand-description table.

## `sources/binutils-gdb/include/opcode/arc-attrs.h`
- Purpose: data-table header that instantiates ARC feature and conflict lists, likely through macro-controlled symbol naming.
- Important symbols/config: `FEATURE_LIST_NAME` macro indirection, inline definition of `const struct feature_type { ... } FEATURE_LIST_NAME[]`, and `CONFLICT_LIST[]` containing incompatible feature bit combinations.
- Dependencies/integration: assumes external feature constants like `BTSCN`, `ARC_OPCODE_ARCALL`, etc. and is meant to be included in a context that wants concrete feature tables, not just declarations.
- Risks: defining actual objects in a header can cause multiple-definition problems unless inclusion discipline is strict; macro-renamable symbol names reduce collisions but also make call sites harder to trace.
- Study notes: this is a code-generation style header. The inclusion context matters as much as the contents.

## `sources/binutils-gdb/include/opcode/arc-func.h`
- Purpose: collection of small static replace helpers that patch ARC relocation/immediate bitfields into instruction words.
- Important symbols/config: each `replace_*` function clears a mask and inserts selected bits from `value` into `insn`; examples include generic widths (`replace_bits8/16/24/word32`), endianness-specific `replace_bits24_be`, long immediates, and split displacement encodings like `replace_disp21h`, `replace_disp25w`, `replace_disp12s`.
- Dependencies/integration: guarded with `#ifndef REPLACE_*` so the header can be safely included multiple times or selectively overridden; functions are `ATTRIBUTE_UNUSED static`, implying inclusion into compilation units that need inline-ish helpers.
- Risks: these helpers trust callers to pre-scale/sign-adjust values correctly; naming conventions (`h`, `w`, `s`, `ls`) encode format knowledge that is not self-validating.
- Study notes: best read alongside the ARC relocation descriptions that consume them. Each function is effectively an executable bitfield diagram.
