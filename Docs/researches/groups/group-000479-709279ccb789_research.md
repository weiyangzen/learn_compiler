## `sources/binutils-gdb/include/coff/xcoff.h`
- Purpose: internal BFD/XCOFF format header defining XCOFF-specific COFF flags, section names/types, relocation numbers, loader-section records, linker hash state, runtime-init records, and archive wire formats.
- Important symbols/configuration: `F_*` file flags, `STYP_*`/`SSUBTYP_*` section kinds, `RS6K_AOUTHDR_*` magic/aux-header flags, `R_*` relocation codes, storage classes like `XMC_*`, loader structs `internal_ldhdr`/`internal_ldsym`/`internal_ldrel`, linker state `xcoff_link_hash_entry`, loader build context `xcoff_loader_info`, archive magic/constants and `xcoff_ar_*` structs.
- Dependencies: relies on BFD/COFF types and macros such as `bfd_vma`, `bfd_size_type`, `asection`, `bfd`, `bfd_link_hash_entry`, `SYMNMLEN`, `C_EXT`, `C_AIX_WEAKEXT`, `areltdata`, `bfd_ardata`.
- Integration role: shared ABI contract for BFD backends, XCOFF linkers/loaders, archive readers, and relocation handlers; comments explicitly tie relocation numbers to `xcoff[64]_ppc_relocate_section`.
- Risks: many layout-sensitive structs represent on-disk formats; `size_t` usage in loader structs means host-size assumptions matter in serializers; macros like `xcoff_big_format_p` depend on archive metadata initialization; flag spaces mix 32/64-bit semantics and import/export/link-time state.
- Study notes: track three domains separately: object sections/relocs, `.loader` metadata, and XCOFF archive format. The linker hash entry is the highest-value structure for understanding how symbol, TOC, descriptor, and loader-symbol state are threaded through linking.

## `sources/binutils-gdb/include/coff/z80.h`
- Purpose: COFF target description for Zilog Z80, mainly section naming, machine/alignment flags, relocation record layout, and relocation codes.
- Important symbols/configuration: section names are redefined without dots (`"text"`, `"data"`, `"bss"`); `F_MACHMASK` stores CPU type in file flags; alignment is encoded in `s_flags` via `COFF_ALIGN_IN_SECTION_HEADER`, `F_ALGNMASK`, `COFF_ENCODE_ALIGNMENT`, `COFF_DECODE_ALIGNMENT`; `Z80MAGIC`/`Z80BADMAG`; relocation struct `external_reloc` and relocations like `R_IMM16`, `R_JR`, `R_IMM24`, `R_WORD0`.
- Dependencies: includes `coff/external.h` and assumes standard COFF machinery consumes `RELOC`/`RELSZ`.
- Integration role: target-specific constants used by assembler/linker/object-reader code for parsing Z80 COFF objects and applying relocations.
- Risks: alignment encoding only preserves 4 bits, so callers must pass a power-of-two exponent that fits; section-name override means generic COFF code must not assume Unix-style dotted names; relocation semantics are compact and target-specific.
- Study notes: compare with `z8k.h`: both reuse the same `external_reloc` shape, but Z80 adds more byte/word-slice relocation variants and custom section-name policy.

## `sources/binutils-gdb/include/coff/z8k.h`
- Purpose: COFF target description for Zilog Z800x variants, defining machine flags, magic, relocation record layout, and relocation numbers.
- Important symbols/configuration: `F_Z8001`/`F_Z8002` identify CPU mode, `F_MACHMASK` masks machine bits, `Z8KMAGIC`/`Z8KBADMAG`, `external_reloc` with explicit `r_offset`, and relocations such as `R_IMM16`, `R_REL16`, `R_CALLR`, `R_SEG`, `R_DISP7`.
- Dependencies: includes `coff/external.h`; COFF consumers use `RELOC` and `RELSZ`.
- Integration role: shared target header for BFD/assembler/linker code handling Z8K COFF objects, especially segmented-mode relocations.
- Risks: comment notes some relocations cannot encode the full offset in-instruction, so `r_offset` is semantically significant; CPU-mode flags in `f_flags` imply object compatibility checks must respect segmented vs non-segmented behavior.
- Study notes: the core distinction from Z80 is segmented-address support and extra nibble/displacement relocations. The `r_offset` field is the main format quirk to understand first.

## `sources/binutils-gdb/include/collectorAPI.h`
- Purpose: public user-callable API header for `libcollector`, exposing experiment sampling/control and dynamic function/module registration.
- Important symbols/configuration: lifecycle/control functions `collector_sample`, `collector_pause`, `collector_resume`, per-thread controls using `pthread_t`, `collector_terminate_expt`; source-line mapping struct `Lineno`; dynamic code hooks `collector_func_load`/`collector_func_unload`; optional module hooks behind `NEED_COLLECTOR_MODULE`.
- Dependencies: includes `<pthread.h>` and uses C/C++ linkage guards.
- Integration role: stable frontend API for instrumented programs or runtimes to notify collector tooling about samples, suspension, dynamically loaded functions, and optionally modules.
- Risks: API exposes raw pointers (`void *vaddr`) and sizes, so caller/runtime agreement on code ranges and line-table lifetimes matters; per-thread control requires valid thread IDs; optional module API changes surface area based on compile-time macro.
- Study notes: this header is deliberately thin: no ownership rules are encoded in types, so implementation/consumer contracts around address validity and `Lineno *lntable` lifetime are the main things to verify elsewhere.

## `sources/binutils-gdb/include/ctf-api.h`
- Purpose: full public API for `libctf`, covering CTF archive/dictionary opening, querying, iteration, mutation, linking, writeout, and error handling.
- Important symbols/configuration: opaque handles `ctf_dict_t`, `ctf_archive_t`, `ctf_id_t`; section carrier `ctf_sect_t`; linker symbol descriptor `ctf_link_sym_t`; link flags `CTF_LINK_*`; root/non-root flags `CTF_ADD_*`; iterator handle `ctf_next_t`; extensive error namespace via `_CTF_ERRORS` and `ECTF_*`; callback typedef families for visits/iteration/linking/dumping.
- Dependencies: includes `sys/types.h`, `inttypes.h`, public format header `ctf.h`, and `zlib.h`; optionally interoperates with opaque `struct bfd`.
- Integration role: this is the main external contract for debuggers, linkers, and other tooling to read `.ctf`, compose dynamic type graphs, deduplicate/link multiple inputs, attach symtab/string-table data, and serialize dictionaries or archives.
- Risks: API is large and stateful; many functions return sentinel values plus out-of-band errors, so callers must consistently use `ctf_errno`/`errp`; some features require BFD-backed builds; archive/dict parent-child relationships and symbol-table endianness are easy misuse points; several interfaces transfer ownership implicitly via allocated buffers/strings.
- Study notes: organize the API mentally into six clusters: opening/closing, querying/iteration, creation/mutation, snapshot/rollback, writeout, and linker integration. The linker path (`ctf_link_*`) is especially central for binutils integration.

## `sources/binutils-gdb/include/ctf.h`
- Purpose: on-disk/in-memory format definition for Compact C Type Format, including headers, type encodings, section layout, archive format, and versioned wire structs.
- Important symbols/configuration: limits like `CTF_MAX_TYPE`, `CTF_MAX_VLEN`, version constants `CTF_VERSION_1`/`_2`/`_3`, header flags `CTF_F_*`, v1/v2 header/type structs, info/name packing macros (`CTF_V*_INFO_*`, `CTF_TYPE_INFO`, `CTF_TYPE_NAME`), kind enums `CTF_K_*`, integer/float encoding macros, slice/array/member/enum/archive structs.
- Dependencies: standard integer/types headers only; designed for use by `libctf` and API consumers.
- Integration role: canonical ABI/schema definition used by readers, writers, linkers, and dump tools. `ctf-api.h` builds its higher-level API directly on these representations.
- Risks: comments explicitly warn that every field must be mirrored in endianness-swapping machinery; version-upgrade behavior is subtle (`CTF_VERSION_1_UPGRADED_3`); packed bitfields/macros hide parent/child type-ID boundaries and string-table multiplexing; archive header is fixed little-endian regardless of host.
- Study notes: the most important conceptual split is between metadata sections (labels/object/function/variable/string) and the graph-like type section. For type decoding, learn `ctt_info`, `ctt_name`, and large-size/member-offset escape conventions first.

## `sources/binutils-gdb/include/demangle.h`
- Purpose: public interface to libiberty demanglers, including option flags, style selection, language-specific entry points, constructor/destructor queries, and the GNU v3 demangle-component tree API.
- Important symbols/configuration: `DMGL_*` option bits and `DEMANGLE_RECURSION_LIMIT`; global `current_demangling_style` and `demangling_styles`; style-name strings; main APIs `cplus_demangle`, `cplus_demangle_v3`, Java/Ada/D/Rust variants; ctor/dtor kind enums and probes; large `demangle_component_type` enum and `demangle_component` AST node.
- Dependencies: includes `libiberty.h`; uses C linkage guards and callback typedef `demangle_callbackref`.
- Integration role: shared frontend used by binutils/GDB-like tools to turn mangled symbols into human-readable names, and by advanced clients to parse/build/print demangle trees directly.
- Risks: `cplus_demangle_set_style` mutates global state and is explicitly not thread-friendly; disabling recursion limit can exhaust stack; component-tree API requires caller-managed memory and correct node typing.
- Study notes: there are really two APIs here: simple string demangling and structured AST-based demangling. The AST half is valuable for canonicalization or custom pretty-printing, but carries much stricter invariants.

## `sources/binutils-gdb/include/diagnostics.h`
- Purpose: compiler-warning control shim providing portable-ish macros for `#pragma GCC diagnostic` push/pop/ignore/error across GCC and Clang.
- Important symbols/configuration: base macros `DIAGNOSTIC_PUSH`, `DIAGNOSTIC_POP`, `DIAGNOSTIC_IGNORE`, `DIAGNOSTIC_ERROR`; compiler/version-specific aliases like `DIAGNOSTIC_IGNORE_STRINGOP_TRUNCATION`, `DIAGNOSTIC_IGNORE_SELF_MOVE`, `DIAGNOSTIC_ERROR_SWITCH`; fallback empty definitions when unsupported.
- Dependencies: relies on preprocessor/compiler builtins (`__GNUC__`, `__clang__`, `__has_warning`); comments mention `ansidecl.h`’s `GCC_VERSION` for call-site gating, but it is not included here.
- Integration role: centralizes warning-suppression policy so source files can locally bracket problematic code without scattering raw pragmas.
- Risks: semantics vary significantly by compiler/version; some warning names themselves trigger warnings on older compilers; empty fallback macros can silently remove intended suppression/error behavior.
- Study notes: treat this as a portability veneer, not a guaranteed abstraction. Call sites still need compiler-version awareness, especially for older GCC pragma behavior noted in the header comments.

## `sources/binutils-gdb/include/dis-asm.h`
- Purpose: main interface between libopcodes disassemblers and callers, defining the callback-based `disassemble_info` context, style enums, option metadata, initialization helpers, and common utility functions.
- Important symbols/configuration: instruction classification `dis_insn_type`; styled output categories `disassembler_style`; callback typedefs `fprintf_ftype`, `fprintf_styled_ftype`, `disassembler_ftype`; large `disassemble_info` struct containing target description, symbol/reloc context, memory and printing callbacks, display controls, result fields (`insn_info_valid`, `insn_type`, `target`), and option string.
- Dependencies: includes `stdio.h`, `string.h`, and `bfd.h`; many fields use BFD symbols/types (`bfd_vma`, `asection`, `asymbol`, `arelent`, `bfd_architecture`, `bfd_endian`).
- Integration role: universal adapter used by objdump/GDB/libopcodes targets so every disassembler can be selected and driven through a common ABI regardless of ISA.
- Risks: `disassemble_info` is state-heavy and partially bidirectional; callers must initialize it correctly and honor callback contracts; public/private `flags` bit partitioning matters; `disassembler_options` may be temporarily mutated despite being `const char *`; correctness can depend on section/symbol context.
- Study notes: learn `disassemble_info` field groups in layers: I/O callbacks, target identity, symbol/reloc context, raw-buffer helpers, presentation knobs, then decoder result outputs. That structure explains most target disassembler interactions.

## `sources/binutils-gdb/include/doubly-linked-list.h`
- Purpose: macro-based, type-enforced doubly linked list implementation generator for C, covering mutating operations and merge sort without opaque containers.
- Important symbols/configuration: public macro families for declaration/definition/invocation (`LINKED_LIST_DECL_*`, `LINKED_LIST_DEFN_*`, `LINKED_LIST_*`); mutators append/prepend/insert/pop/remove/swap/swap-lists; sorting helpers `LINKED_LIST_MERGE_SORT*` plus private `_MERGE_SORT_*` implementation macros.
- Dependencies: no includes; depends on user-provided node type with `prev`/`next` members and wrapper type with `first`/`last`/`size`.
- Integration role: reusable header-only codegen utility for projects wanting container-specific linked lists with compile-time type naming rather than `void *` genericity.
- Risks: correctness depends entirely on structural conventions and preconditions (`new_->prev`/`next` must be `NULL`, wrapper metadata must exist); macro expansion can be hard to debug; `swap` manipulates adjacency through raw pointer rewrites and deserves edge-case scrutiny; “private” macros are only conventionally private.
- Study notes: separate the API into wrapper-aware operations and raw-node merge-sort internals. The merge sort implementation is straightforward turtle/hare split plus stable merge, but wrapper `last` is recomputed with a full traversal.

## `sources/binutils-gdb/include/dwarf2.def`
- Purpose: X-macro definition file enumerating DWARF constants across tags, forms, attributes, ops, encodings, CFA ops, name-index attributes, and unit types.
- Important symbols/configuration: macro protocol `DW_FIRST_*`, `DW_*`, `DW_*_DUP`, `DW_END_*`; large tables for `DW_TAG_*`, `DW_FORM_*`, `DW_AT_*`, `DW_OP_*`, `DW_ATE_*`, `DW_CFA_*`, `DW_IDX_*`, `DW_UT_*`; includes standardized, GNU, vendor, and architecture-specific extensions.
- Dependencies: intentionally none beyond the includer defining the macro family; consumed by headers/source generators like `dwarf2.h`.
- Integration role: single source of truth for DWARF numeric constants, enabling multiple generated views such as enums, lookup tables, or string maps with consistent values.
- Risks: duplicate-value entries require includers to respect `_DUP` semantics; one visible typo/oddity is use of `DW_TAG(...)` for `DW_AT_GNU_numerator`/`denominator`/`bias`, which may be intentional macro reuse or a maintenance hazard depending on includer expectations.
- Study notes: treat this file as declarative data, not API. Its value is in reuse: understand the macro contract first, then the constant tables.

## `sources/binutils-gdb/include/dwarf2.h`
- Purpose: public DWARF constants/types header built from `dwarf2.def`, plus additional enums, EH encoding constants, section identifiers, and name-lookup function prototypes.
- Important symbols/configuration: macro redefinitions turn `dwarf2.def` into enums like `dwarf_tag`, `dwarf_form`, `dwarf_attribute`, `dwarf_location_atom`, etc.; additional enums cover decimal sign, endianity, array ordering, access/visibility/virtuality, calling conventions, line-number ops, location/range list entries, source languages, macro records; exported helpers `get_DW_*_name`.
- Dependencies: includes `dwarf2.def`; uses C/C++ linkage guards.
- Integration role: main consumable DWARF constant API for parsers, emitters, debuggers, and utilities needing both numeric enums and symbolic-name helpers.
- Risks: compatibility aliases like `DW_AT_stride_size` and `DW_AT_stride` preserve deprecated spellings; enum values intentionally mix standards and vendor extensions; correctness of generated enums depends on `dwarf2.def` staying consistent with macro expectations.
- Study notes: this file is the “interpreted” counterpart to `dwarf2.def`. If researching a DWARF consumer, start here for usable enums and helper entry points; drop to `.def` only when you need generator mechanics or exhaustive extension coverage.

## `sources/binutils-gdb/include/dyn-string.h`
- Purpose: abstract dynamic string API exposing a heap-managed mutable NUL-terminated string object.
- Important symbols/configuration: `struct dyn_string` fields `allocated`, `length`, `s`; typedef `dyn_string_t`; cheap access macros `dyn_string_length`, `dyn_string_buf`, `dyn_string_compare`; APIs for lifecycle, resize/clear, copy, prepend/insert/append, substring, equality, and buffer release.
- Dependencies: none included here, but `dyn_string_compare` uses `strcmp`, so includers/implementation need standard string support.
- Integration role: simple shared utility for C code that wants a structured mutable string abstraction without manually carrying capacity and length.
- Risks: API uses `int` for lengths/capacities, so very large strings are not representable; ownership transfer via `dyn_string_release` is explicit but easy to misuse; callers can access `s` directly through macros, bypassing invariants.
- Study notes: this is a minimal pre-`std::string` style utility. Focus on ownership/lifetime conventions and the fact that the public struct layout is not opaque.

## `sources/binutils-gdb/include/elf/aarch64.h`
- Purpose: AArch64 ELF ABI header for BFD, defining program/section/dynamic tags, attribute-tag enums, symbol flags, and a large relocation-number table for both ILP32 (`P32`) and LP64.
- Important symbols/configuration: program headers `PT_AARCH64_*`; section names/types `SEC_AARCH64_ATTRIBUTES`, `SHT_AARCH64_*`; section flags `SHF_ENTRYSECT`, `SHF_COMDEF`; dynamic tags `DT_AARCH64_*`; symbol other-bit `STO_AARCH64_VARIANT_PCS`; attribute enums `Tag_Feature_Set`, `Tag_PAuth_Info`; relocation enum generated via `START_RELOC_NUMBERS` with families for ABS/PREL, MOVW group relocs, GOT/TLS/TLSDESC, control flow, and dynamic relocations.
- Dependencies: includes `elf/reloc-macros.h` and expects generic ELF constants like `PT_LOPROC`, `SHT_LOPROC`, `DT_LOPROC`.
- Integration role: canonical constants for AArch64 assemblers, linkers, loaders, disassemblers, and ELF inspection tools; relocation numbering is the central cross-component ABI.
- Risks: relocation space is dense and split across P32 and LP64 variants with similar names; aliasing relocs are conditionally suppressed under `RELOC_MACROS_GEN_FUNC`; ABI evolution is reflected in newer MTE/pauth section types and dynamic tags, so old consumers may lag.
- Study notes: study relocations by family rather than numerically: absolute/PC-relative, page+lo12 address synthesis, GOT, TLS models, TLSDESC, then runtime dynamic relocs. That matches how code generators and linkers use them.

## `sources/binutils-gdb/include/elf/alpha.h`
- Purpose: Alpha ELF ABI definitions for BFD, covering ELF flags, special section/symbol/dynamic-tag values, register-info struct, and relocation numbers.
- Important symbols/configuration: ELF header flags `EF_ALPHA_32BIT`, `EF_ALPHA_CANRELAX`; section flag/type `SHF_ALPHA_GPREL`, `SHT_ALPHA_DEBUG`, `SHT_ALPHA_REGINFO`; `Elf64_RegInfo`; symbol `st_other` values `STO_ALPHA_NOPV`, `STO_ALPHA_STD_GPLOAD`; `DT_ALPHA_PLTRO`; relocation enum `R_ALPHA_*` including GP-relative, branch, shared-library, and TLS relocations; `LITUSE_ALPHA_*` hint kinds.
- Dependencies: includes `elf/reloc-macros.h`; expects generic ELF macros/types.
- Integration role: shared ABI surface for Alpha object production and consumption, especially linker relaxation, GP handling, and TLS relocation processing.
- Risks: comments note parts are “not actually implemented by BFD”, so header coverage can exceed backend behavior; GP-relative and literal-use relocations encode target-specific calling/data model assumptions that generic ELF logic must not flatten.
- Study notes: Alpha’s distinctive concepts here are GP management and `LITUSE` optimization hints. Those are the first things to map when reading Alpha relocation code.

## `sources/binutils-gdb/include/elf/amdgpu.h`
- Purpose: AMDGPU ELF ABI constants for BFD, including HSA ABI versions, machine IDs, feature flags, note types, and relocation numbers.
- Important symbols/configuration: `ELFABIVERSION_AMDGPU_HSA_V*`; machine mask `EF_AMDGPU_MACH` and large `EF_AMDGPU_MACH_AMDGCN_*` catalog including generic families; feature bits for v3/v4/v6 code objects (`XNACK`, `SRAMECC`, generic-version field); note `NT_AMDGPU_METADATA`; relocation enum `R_AMDGPU_*`.
- Dependencies: includes `elf/reloc-macros.h`.
- Integration role: central constant table used by ELF readers/writers and toolchain components to interpret AMDGPU object headers, identify GPU targets, and apply relocations.
- Risks: many machine codes are architecture-generation specific and easy to misclassify; feature-bit interpretation depends on ABI version; comments point to LLVM docs as the semantic authority, so numeric definitions alone are not enough for full behavior.
- Study notes: separate concerns into header ABI versioning, machine identification, and feature subfields. The relocation set here is small compared to the machine catalog; the header metadata is the more important part of this file.

## `sources/binutils-gdb/include/elf/arc-cpu.def`
- Purpose: declarative list of ARC processor variants consumed by macro-based generators.
- Important symbols/configuration: entries invoke macros like `ARC_CPU_TYPE_A7xx`, `ARC_CPU_TYPE_AV2EM`, `ARC_CPU_TYPE_AV2HS`, `ARC_CPU_TYPE_A6xx`; variant names include `arc700`, `nps400`, `em4_fpuda`, `quarkse_em`, `hs38_linux`, `hs4x_rel31`; feature bit combinations use tokens like `CD`, `DPA`, `SPX`, `DPX`; terminates with `ARC_CPU_TYPE_NONE`.
- Dependencies: requires includer-defined macros and feature tokens; by itself it is not a complete C translation unit.
- Integration role: single-source enumerator for ARC CPU name/feature mappings, likely reused to generate tables or enums consistently across assembler/linker/disassembler components.
- Risks: semantics of feature bits are entirely external to this file; because it is macro data, includer contract mistakes can silently generate wrong tables; aliases like `arcem` and `em` share values and need consistent handling.
- Study notes: treat it like `dwarf2.def` but smaller and target-specific. Research the includer macros to understand what artifacts are generated from these CPU rows.
