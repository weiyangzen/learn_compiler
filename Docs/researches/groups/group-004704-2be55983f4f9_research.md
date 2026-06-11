## `sources/elfutils/backends/i386_reloc.def`
Purpose: declarative relocation table for i386 used by backend relocation hook generation via `RELOC_TYPE`. Important config: each entry tags a relocation as valid in `REL`, `EXEC`, and/or `DYN`, including TLS and `IRELATIVE`; integration is through generated code in `common-reloc.c`. Risk/study note: correctness here directly controls symbolic relocation naming/validation, so uncommon TLS descriptor entries and `GOT32X` are worth checking against consumers when debugging loader or linker edge cases.

## `sources/elfutils/backends/i386_retval.c`
Purpose: computes DWARF expressions describing Linux/i386 return-value locations from a function type DIE. Important symbols: `loc_intreg`, `loc_fpreg`, `loc_aggregate`, and `i386_return_value_location`; dependencies are libdw/libdwarf helpers from `libebl_CPU.h` like `dwarf_peeled_die_type`, `dwarf_is_pointer`, and `CASE_POINTER`. Integration role: backend hook for pretty-printing/unwinding ABI results; risk is that only basic scalar/aggregate rules are modeled, with unknown-but-well-formed types collapsed to `-2`, so exotic DWARF encodings or large FP returns are intentionally unsupported.

## `sources/elfutils/backends/i386_symbol.c`
Purpose: i386 symbol/section helper hooks. Important symbols: `i386_gotpc_reloc_check`, `i386_reloc_simple_type`, `i386_debugscn_p`, plus external `generic_debugscn_p`; dependencies are ELF relocation constants and section-name checks. Integration role: augments generic backend logic with GOTPC detection, relocation width typing, and `.stab`/`.stabstr` debug-section recognition; risk is narrow handling of “simple” relocations, returning `ELF_T_NUM` for everything else.

## `sources/elfutils/backends/i386_unwind.c`
Purpose: fallback frame-pointer unwinder for i386 when CFI is unavailable. Important symbols: `ESP`, `EBP`, `i386_unwind`; dependencies are callback interfaces `getfunc`, `setfunc`, and `readfunc`. Integration role: walks classic `EBP` chains (`ret = *(fp+4)`, `sp = fp+8`, `fp = *fp`); risk is that it only supports traditional frame-pointer layouts and rejects frameless/optimized code or unusual stacks.

## `sources/elfutils/backends/ia64_init.c`
Purpose: initializes the IA-64 backend hook table. Important symbols: `BACKEND ia64_`, `RELOC_PREFIX R_IA64_`, `ia64_init`, and generated relocation init from `common-reloc.c`. Integration role: wires relocation, tag/flag naming, register info, return-value, and relocation-target validation hooks into `Ebl`; risk is mostly configuration drift if a new IA-64 hook is added elsewhere but not registered here.

## `sources/elfutils/backends/ia64_regs.c`
Purpose: maps IA-64 DWARF register numbers to names, classes, sizes, and types. Important symbols: `ia64_register_info`, large switch over integer/FPU/branch/special/application/NAT/predicate ranges; dependencies are string helpers and DWARF encodings. Integration role: central register metadata source for displays and note decoding; visible risk is the suspicious `#define BACKEND i386_` even though the function is `ia64_register_info`, which looks like a backend-macro typo worth verifying because hook name generation depends on it.

## `sources/elfutils/backends/ia64_reloc.def`
Purpose: IA-64 relocation manifest for generated relocation hooks. Important config: dense coverage of direct, GP-relative, PC-relative, function-pointer, segment/section-relative, and TLS relocations, plus `NO_RELATIVE_RELOC 1`. Integration role: feeds common relocation-name/check generation; risk/study note: `NO_RELATIVE_RELOC` changes generic behavior, so this file is part of backend policy, not just naming.

## `sources/elfutils/backends/ia64_retval.c`
Purpose: implements IA-64 ABI return-value placement, including homogeneous floating-point aggregates. Important symbols: multi-register `loc_intreg`, generated `loc_fpreg_*`, `loc_aggregate`, `compute_hfa`, `hfa_type`, `ia64_return_value_location`; dependencies are deep DWARF type traversal helpers. Integration role: one of the richer ABI hooks here, deciding between integer registers, FP registers, HFA packing, or hidden-address return; risk is recursive HFA logic complexity, especially unions/arrays and mixed encodings, where unsupported cases surface as `9`/`-2`.

## `sources/elfutils/backends/ia64_symbol.c`
Purpose: IA-64-specific segment/tag/flag/section naming and relocation typing. Important symbols: `ia64_segment_type_name`, `ia64_dynamic_tag_name/check`, `ia64_machine_flag_check`, `ia64_machine_section_flag_check`, `ia64_section_type_name`, `ia64_reloc_simple_type`, `ia64_check_reloc_target_type`. Integration role: validates IA-64-specific ELF metadata and treats `SHT_IA_64_UNWIND` as a legal relocation target; risk is endianness-sensitive relocation typing, which returns usable `Elf_Type` only when relocation kind matches the file data encoding.

## `sources/elfutils/backends/libebl_CPU.h`
Purpose: common per-CPU backend interface glue. Important symbols/config: `EBLHOOK` token-pasting macros, `HOOK`, external `generic_debugscn_p`, helper macros `DWARF_TAG_OR_RETURN` and `CASE_POINTER`, plus inline helpers `dwarf_peeled_die_type` and `dwarf_is_pointer`; dependency is `libeblP.h` and libdw APIs. Integration role: every backend includes this to generate backend-specific hook names and shared DWARF logic; risk/study note: many backend retval implementations rely on these helpers’ exact semantics, especially “unspecified type => no return value”.

## `sources/elfutils/backends/libebl_PERF_FLAGS.h`
Purpose: internal mapping from Linux `perf` sampled-register bitmasks to the minimal register sets needed for unwinding. Important config: architecture-gated inclusion of `asm/perf_regs.h`, per-arch mask macros like `PERF_FRAME_REGISTERS_I386`, `..._X86_64`, `..._ARM`, `..._AARCH64`, and helper `generic_sample_sp_pc`. Integration role: lets backends or higher layers request enough sampled registers for stack unwinding; risk is compile-time platform dependence and silent fallback to `0` masks when kernel headers for the target arch are unavailable.

## `sources/elfutils/backends/linux-core-note.c`
Purpose: shared Linux core-note schema/parser template included by per-arch corenote files. Important symbols/config: packed note-layout structs (`siginfo`, `timeval`, `prstatus`, `prpsinfo`), item tables `prstatus_items`, `prpsinfo_items`, `vmcoreinfo_items`, and `EBLHOOK(core_note)`; dependencies come from includers defining type/alignment macros, register tables, and optional `EXTRA_NOTES`. Integration role: converts raw `NT_PRSTATUS`, `NT_PRPSINFO`, `VMCOREINFO`, and arch-specific note records into structured `Ebl_Core_Item` metadata; risk is exact-size matching, so any kernel layout mismatch or arch macro mistake causes whole-note rejection.

## `sources/elfutils/backends/loongarch_cfi.c`
Purpose: encodes default DWARF CFI assumptions for LoongArch. Important symbols: `loongarch_abi_cfi`, static `abi_cfi`, `data_alignment_factor = -4`, `return_address_register = 1`; dependencies are DWARF CFA opcodes and `ULEB128_7` encoding macros. Integration role: supplies unwinder defaults for CFA, SP, RA, callee-saved integer/FP registers; risk/study note: the hardcoded data-alignment factor and saved-register set are ABI assumptions that must stay aligned with the LoongArch ELF ABI.

## `sources/elfutils/backends/loongarch_corenote.c`
Purpose: defines LoongArch Linux core-note register layout, then instantiates generic Linux note parsing. Important config: 64-bit `ULONG`, `PRSTATUS_REGS_SIZE (45 * 8)`, `prstatus_regs` covering `r0..r31`, and extra named CSR/orig registers via `PRSTATUS_REGSET_ITEMS`. Integration role: makes `linux-core-note.c` emit correct register/item mappings for LoongArch core dumps; risk is that reserved slots 40–44 are ignored, so future kernel use of them would need explicit extension.

## `sources/elfutils/backends/loongarch_init.c`
Purpose: initializes LoongArch backend hooks. Important symbols: `loongarch_init`, relocation generation via `common-reloc.c`, `eh->frame_nregs = 74`, and hook registration for core notes, ABI CFI, live-register capture, return-value analysis, special-symbol checks, and fallback unwind. Integration role: central backend entry point; risk is configuration sensitivity because frame register count and hook set must match register-numbering logic elsewhere.

## `sources/elfutils/backends/loongarch_initreg.c`
Purpose: fetches live LoongArch thread registers via `ptrace`. Important symbols: `loongarch_set_initial_registers_tid`, `PTRACE_GETREGSET` for `NT_PRSTATUS` and `NT_FPREGSET`, manual setting of constant `$r0`, PC from `csr_era`, and FPRs from `user_fp_struct`. Integration role: seeds unwinding/debug sessions from a running Linux thread; risk is strict compile-time gating (`__loongarch__ && __linux__`) and assumption that only low 64 bits of FP registers matter.

## `sources/elfutils/backends/loongarch_regs.c`
Purpose: maps LoongArch DWARF register numbers to names and metadata. Important symbols: `loongarch_register_info`, integer aliases (`zero`, `ra`, `tp`, `sp`, `a*`, `t*`, `u0`, `fp`, `s*`) and FPR aliases (`fa*`, `ft*`, `fs*`); dependency is `ebl->class` for XLEN. Integration role: backend register-display source; risk is that only 0–63 are recognized even though `frame_nregs` is 74, so higher logical frame registers are not name-resolved here.

## `sources/elfutils/backends/loongarch_reloc.def`
Purpose: relocation manifest for LoongArch. Important config: includes runtime relocations (`RELATIVE`, `JUMP_SLOT`, TLS, `IRELATIVE`) and a large set of static relocation-expression/SOP forms, relaxations, ULEB128 edits, and TLS descriptor variants. Integration role: generated relocation naming/validation backbone for the LoongArch backend; risk is breadth, since assembler/linker evolution around SOP and relaxation relocs can easily outgrow static tables.

## `sources/elfutils/backends/loongarch_retval.c`
Purpose: computes LoongArch return-value locations for scalars, composites, floats, and complex floats. Important symbols: `dwarf_bytesize_aux`, `pass_in_gpr`, `pass_by_ref`, `pass_in_fpr`, `loongarch_return_value_location`; dependencies are DWARF size/encoding queries. Integration role: models the LP64-style ABI rule that values up to 16 bytes return in `a0/a1` or `fa0/fa1`, larger aggregates by hidden reference; risk is simplified aggregate handling with no flattening logic beyond size-based classification.

## `sources/elfutils/backends/loongarch_symbol.c`
Purpose: LoongArch relocation typing, machine-flag validation, and special-symbol exceptions. Important symbols: `loongarch_reloc_simple_type`, `loongarch_machine_flag_check`, `loongarch_check_special_symbol`; dependencies are ELF section walking and LoongArch flag constants. Integration role: supports relocation application and permits `_GLOBAL_OFFSET_TABLE_` values within `.got` even when associated with `.got`/`.got.plt`; risk is linear section scan in the special-symbol path and intentionally narrow recognition of exceptional symbols.

## `sources/elfutils/backends/loongarch_unwind.c`
Purpose: fallback unwinder using LoongArch frame-pointer conventions. Important symbols: `RA_REG`, `SP_REG`, `FP_REG`, `RA_OFFSET`, `FP_OFFSET`, `EBLHOOK(unwind)`; dependencies are register/memory callbacks. Integration role: updates PC from current RA and then tries to recover prior RA/FP/SP from memory below `fp`; risk is weak validation, non-fatal `setfunc` failures, and reliance on a specific FP save layout, so optimized or nonstandard frames may partially unwind with stale state.

## `sources/elfutils/backends/m68k_cfi.c`
Purpose: default DWARF CFI for m68k. Important symbols: `m68k_abi_cfi`, saved-register list for `%d2-%d7` and `%a2-%a6`, CFA based on SP, `return_address_register = 24`. Integration role: provides minimal ABI unwind defaults when no explicit CFI says otherwise; risk is intentionally limited scope, with no modeling for FPU preservation.

## `sources/elfutils/backends/m68k_corenote.c`
Purpose: m68k Linux core-note layout and register mapping. Important config: `prstatus_regs` remaps raw kernel order into DWARF `d*`, `a*`, and `pc`; `FPREGSET_SIZE` describes 96-bit FP registers; alignment/type macros are 16-bit-heavy for UID/GID and packed note layout. Integration role: includes `linux-core-note.c` to parse PRSTATUS/FPREGSET notes for m68k cores; risk is exact offset dependence, especially around nonstandard 96-bit FP register packing.

## `sources/elfutils/backends/m68k_init.c`
Purpose: installs m68k backend hooks. Important symbols: `m68k_init`, generated relocation init, `eh->frame_nregs = 25`, and hooks for GOTPC check, return-value logic, register info, core notes, ABI CFI, and live-register capture. Integration role: backend entry point; risk is omission of fallback unwind hook, meaning behavior depends more heavily on CFI or initial register capture.

## `sources/elfutils/backends/m68k_initreg.c`
Purpose: obtains live m68k registers via `PTRACE_GETREGS`. Important symbols: `m68k_set_initial_registers_tid`, manual translation from `user_regs_struct` fields to 16 DWARF GPRs plus PC. Integration role: seeds register state for debugging/unwinding on Linux/m68k; risk is compile-time platform gating and dependence on exact kernel `user_regs_struct` field names.

## `sources/elfutils/backends/m68k_regs.c`
Purpose: register metadata for m68k DWARF numbers 0–24. Important symbols: `m68k_register_info`, `%d0-%d7`, `%a0-%a7`, `%fp0-%fp7`, and `%pc`; types distinguish signed data, address, and 96-bit float registers. Integration role: shared naming/type layer for note parsing and UI output; risk is hard upper bound of 24, so any extended/control registers are intentionally out of scope.

## `sources/elfutils/backends/m68k_reloc.def`
Purpose: declarative m68k relocation table. Important config: covers direct, PC-relative, GOT/PLT, and TLS relocation families, with runtime entries (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`). Integration role: input to generated relocation support; risk/study note: all direct-width relocations are marked valid in `REL|EXEC|DYN`, so policy is permissive.

## `sources/elfutils/backends/m68k_retval.c`
Purpose: models Linux/m68k return-value ABI. Important symbols: `loc_intreg` (`%d0/%d1`), `loc_ptrreg` (`%a0`), `loc_fpreg` (`%fp0`), `loc_aggregate` (`%a0` hidden pointer), and `m68k_return_value_location`. Integration role: uses DWARF type/encoding to choose integer, pointer, FP, or aggregate-return locations; risk is simple size-threshold logic and lack of special handling beyond base/pointer/aggregate classes.

## `sources/elfutils/backends/m68k_symbol.c`
Purpose: m68k GOT-reference detection and simple relocation typing. Important symbols: `m68k_gotpc_reloc_check` recognizes `R_68K_GOT{32,16,8}`, `m68k_reloc_simple_type` maps width relocs to `ELF_T_*`. Integration role: small helper layer for relocation consumers; risk is strict whitelist behavior for both GOTPC and simple-type recognition.

## `sources/elfutils/backends/mips_cfi.c`
Purpose: default ABI CFI for MIPS. Important symbols: `mips_abi_cfi`, CFA on register 31, callee-saved `s0-s7`, `gp`, `sp`, `fp`, plus `DW_CFA_val_offset` on `sp`; `return_address_register = 31`. Integration role: unwinder fallback metadata; risk is the unusual initial `DW_CFA_def_cfa` on register 31 as encoded here, so this file deserves comparison with the intended ABI rule if unwind behavior looks odd.

## `sources/elfutils/backends/mips_corenote.c`
Purpose: MIPS Linux core-note layout glue. Important config: `prstatus_regs` and `PRSTATUS_REGSET_ITEMS` are parameterized by `BITS`, but the file hard-defines `BITS 64` before the guard, so this instantiation is effectively 64-bit only as shown. Integration role: includes `linux-core-note.c` to decode MIPS PRSTATUS; risk is that the `#ifndef BITS` block is dead code here, which makes 32-bit reuse questionable.

## `sources/elfutils/backends/mips_init.c`
Purpose: initializes the MIPS backend. Important symbols/config: `RELOC_TYPE_ID(type) ((type) & 0xff)` for packed MIPS64 relocation words, `mips_init`, `eh->frame_nregs = 71`, and hooks for relocation typing, live-register capture, CFI, fallback unwind, register info, return-value logic, and core notes. Integration role: central MIPS backend assembly; risk is dependence on MIPS-specific relocation encoding rules from `libelfP.h`.

## `sources/elfutils/backends/mips_initreg.c`
Purpose: obtains initial MIPS thread register state. Important symbols: `mips_set_initial_registers_tid`, `PTRACE_GETREGS`, PC from `cp0_epc`, general registers from `pt_regs.regs[0]`. Integration role: initializes live-process unwinding; risk is that only PC and GPRs are captured, with no FP or special-register loading.

## `sources/elfutils/backends/mips_regs.c`
Purpose: names MIPS DWARF registers 0–71. Important symbols: `mips_register_info` covers integer registers `$0..$31`, `lo`, `hi`, `pc`, `bad`, `sr`, `cause`, FPRs `f0..f31`, `fsr`, and `fir`; dependencies are DWARF types and `system.h`. Integration role: presentation/type layer for MIPS state; risk is that register widths are hardcoded to 32-bit integer and 64-bit FP semantics regardless of ELF class.

## `sources/elfutils/backends/mips_reloc.def`
Purpose: relocation manifest for MIPS. Important config: covers classic MIPS relocs, GOT/CALL/HI16/LO16 families, TLS, PC-relative compact forms, and GNU extensions; many are `REL`-only, with some runtime `DYN` TLS entries. Integration role: feeds generated relocation logic, with special relevance because MIPS64 may pack multiple relocation types into one word. Risk/study note: policy is architecture-specific and looser for some runtime-looking relocs like `COPY`/`JUMP_SLOT`, both tagged `REL` here.

## `sources/elfutils/backends/mips_retval.c`
Purpose: computes MIPS return-value locations, adjusting for O32 vs 64-bit register size. Important symbols: `loc_intreg_o32`, `loc_intreg`, `loc_fpreg_o32`, `loc_fpreg`, `loc_aggregate`, `ARCH_LOC`, and `mips_return_value_location`; dependencies include direct access to `functypedie->cu->dbg->elf` and `gelf_getclass`. Integration role: chooses integer vs FP return registers and aggregate hidden-pointer returns; risks are manual typedef peeling instead of `dwarf_peeled_die_type`, dependence on internal libdw structs (`libdwP.h`), and limited handling for large FP returns.

## `sources/elfutils/backends/mips_symbol.c`
Purpose: simple relocation typing for MIPS, including ELF64 packed relocation decoding. Important symbols: `mips_reloc_simple_type`, `ELF64_MIPS_R_TYPE1(type)`, and dependency on `ebl->elf->class`. Integration role: maps packed or plain relocation IDs to width types used by relocation readers; risk is that only the first relocation slot in a packed MIPS64 relocation word is considered.

## `sources/elfutils/backends/mips_unwind.c`
Purpose: fallback MIPS frame-pointer unwinder. Important symbols: `SP_REG`, `FP_REG`, `LR_REG`, offsets `0/8/16`, and `EBLHOOK(unwind)`. Integration role: seeds PC from current `lr`, then tries to read prior `lr/fp` from the frame and advances SP by a fixed constant; risk is weak validation and heavy dependence on a single frame layout, so non-frame-pointer or ABI-variant code may mis-unwind.

## `sources/elfutils/backends/ppc64_corenote.c`
Purpose: 64-bit PowerPC core-note specialization by defining `BITS 64` and including the shared PowerPC corenote template. Integration role: reuses `ppc_corenote.c` verbatim for PPC64 layout. Risk/study note: behavior is entirely inherited; any PPC64-specific divergence must happen in the shared template or via note consumers.

## `sources/elfutils/backends/ppc64_init.c`
Purpose: initializes PPC64 backend hooks and discovers `.opd` function-descriptor data. Important symbols: `ppc64_init`, many hook registrations, `eh->frame_nregs = (114 - 1) + 32`, and `.opd` scanning that stores `fd_addr`/`fd_data`. Integration role: one of the richer initializers, enabling PPC64 ABI validation, auxv/object attributes, unwinding, and symbol-value resolution through function descriptors; risk is that `.opd` discovery relies on section naming and skips relocatable files.

## `sources/elfutils/backends/ppc64_reloc.def`
Purpose: PPC64 relocation manifest. Important config: broad coverage of address, PLT/TOC, DS-form, TLS, IRELATIVE/JMP_IREL, and high/ha/higher/highera/higest variants, with notes documenting deliberately permissive `EXEC`/`DYN` tagging for some “not really kosher” uses. Integration role: generated relocation policy/naming. Risk/study note: the file encodes ABI nuance in comments as much as in flags, so consumers troubleshooting odd relocations should read both.

## `sources/elfutils/backends/ppc64_resolve_sym.c`
Purpose: resolves PPC64 symbol values through `.opd` function descriptors. Important symbols: `ppc64_resolve_sym_value`, `fd_addr`, `fd_data`, and `elf64_xlatetom` to extract the first `Elf64_Addr` from a 3-word descriptor. Integration role: post-processes symbol values so function symbols point at entry code instead of descriptor slots; risk is that it only works when `.opd` metadata was found during init and the queried address lies inside that section.

## `sources/elfutils/backends/ppc64_retval.c`
Purpose: computes Linux/PPC64 return-value locations. Important symbols: integer `r3`, FP pieces from `f1..f4`, vector `vr2`, aggregate hidden address in `r3`, and `ppc64_return_value_location`; dependencies are DWARF size/encoding and vector attribute checks. Integration role: supports scalar, FP, vector, small-string/char-array, and aggregate classification; risk is simplified treatment of arrays/strings and no special casing for ELFv1 vs ELFv2 ABI differences beyond register rules shown here.

## `sources/elfutils/backends/ppc64_symbol.c`
Purpose: PPC64 relocation typing, dynamic-tag naming, machine/symbol special-case checks, and PLT policy. Important symbols: `ppc64_reloc_simple_type`, `ppc64_dynamic_tag_name/check`, `ppc64_check_special_symbol`, `ppc64_bss_plt_p`, `ppc64_machine_flag_check`, `ppc64_check_st_other_bits`. Integration role: validates PPC64-specific ELF semantics, especially `.opd` and local-entry bits; risk is that `check_st_other_bits` only returns true when `PPC64_LOCAL_ENTRY_OFFSET(st_other) != 0`, which is strict and worth verifying against accepted zero-offset cases.

## `sources/elfutils/backends/ppc64_unwind.c`
Purpose: fallback PPC64 stack unwinder using the PowerPC backchain plus LR save area. Important symbols: `LR_REG 65`, `SP_REG 1`, `LR_OFFSET 16`, and `EBLHOOK(unwind)`. Integration role: reads previous SP from current SP, previous LR from `newSp + 16`, updates state, and treats upward-growing SP values as sanity; risk is fixed-layout dependence and the non-obvious use of register 65 for LR instead of 108.

## `sources/elfutils/backends/ppc_attrs.c`
Purpose: decodes GNU PowerPC object-attribute tags and aliases the same logic for PPC64. Important symbols: `ppc_check_object_attribute`, tag names for FP ABI, vector ABI, and struct-return ABI, plus string tables for value decoding; `ppc64_check_object_attribute` is an alias. Integration role: object-attribute interpretation hook used during metadata validation/display; risk is vendor/tag whitelist behavior, with everything outside known GNU tags returning false.

## `sources/elfutils/backends/ppc_auxv.c`
Purpose: decodes PowerPC `AT_HWCAP` auxv bits into names. Important symbols: `EBLHOOK(auxv_info)` and the packed `"b"` format string listing hardware capability labels; `ppc64_auxv_info` is an alias. Integration role: architecture-specific auxv pretty-printing. Risk/study note: the bit-name string order is ABI-sensitive and must match the kernel’s `AT_HWCAP` bit numbering exactly.

## `sources/elfutils/backends/ppc_cfi.c`
Purpose: default DWARF CFI for PowerPC/PPC64. Important symbols: `ppc_abi_cfi`, saved `r2`, `r13`, `r14-r31`, LR register 65, data-alignment factor based on ELF class, and PPC64 alias `ppc64_abi_cfi`. Integration role: baseline unwind assumptions for both 32- and 64-bit PowerPC. Risk is that vector non-volatile registers are only noted in comments because their DWARF numbers lie outside supported CFI range.

## `sources/elfutils/backends/ppc_corenote.c`
Purpose: shared PowerPC/PPC64 Linux core-note mapping template. Important config: `BITS`-dependent `prstatus_regs`, FP/Altivec/SPE/TM extra note mappings, type/alignment macros, and named PRSTATUS extras (`nip`, `orig_gpr3`). Integration role: included directly by `ppc64_corenote.c` and used for PPC32 as-is; risk is complexity from many optional note types and unofficial register numbers like `vscr` 67.

## `sources/elfutils/backends/ppc_init.c`
Purpose: initializes the 32-bit PowerPC backend. Important symbols: `ppc_init`, relocation generation, `eh->frame_nregs = (114 - 1) + 32`, and hooks for metadata checks, auxv, object attributes, ABI CFI, live-register capture, and DWARF-reg normalization. Integration role: PPC entry point parallel to PPC64 but without symbol-resolution or unwind hooks. Risk is divergence from PPC64 behavior, especially if shared logic changes but only one initializer is updated.

## `sources/elfutils/backends/ppc_initreg.c`
Purpose: normalizes PPC DWARF register numbering and fetches live PPC/PPC64 registers. Important symbols: `ppc_dwarf_to_regno` (mapping LR 108 -> 65 and vector 1200+ into contiguous range), `ppc_set_initial_registers_tid`, `PTRACE_GETREGSET`, 32-bit compatibility `pt_regs32`, and aliases for PPC64. Integration role: crucial bridge between kernel ptrace layouts and elfutils DWARF register model; risk is explicit acknowledgment of inconsistent LR numbering across sources.

## `sources/elfutils/backends/ppc_regs.c`
Purpose: names PowerPC DWARF registers across integer, FP, control, vector, and SPR spaces. Important symbols: `ppc_register_info`, aliases to `ppc64_register_info`, register sets `r*`, `f*`, `cr`, `fpscr`, `msr`, `lr`, `ctr`, `spr*`, `vr*`, and type/bit classification. Integration role: broad register metadata provider shared by PPC and PPC64; risk is the very large, sparse register space where unofficial assignments (`vscr`) and dual LR numbering can confuse consumers.

## `sources/elfutils/backends/ppc_reloc.def`
Purpose: PowerPC relocation manifest. Important config: direct, PLT/GOT, SDA, TLS, embedded/Diab extensions, and notes explaining permissive acceptance of some non-kosher uses in `EXEC`/`DYN`. Integration role: generated relocation support for PPC. Risk/study note: comments document policy exceptions that matter when interpreting why certain relocations are accepted despite ABI caveats.

## `sources/elfutils/backends/ppc_retval.c`
Purpose: models Linux/PPC return-value ABI. Important symbols: integer `r3-r6`, `f1`, vector `vr2`, aggregate hidden pointer in `r3`, `SVR4_STRUCT_RETURN` disabled, and placeholder `ppc_altivec_abi()` always returning true. Integration role: classifies small scalars, Altivec vectors, and aggregates for return-location reporting; risk is that vector handling depends on a stubbed ABI check and struct-return policy is hardcoded rather than attribute-driven.

## `sources/elfutils/backends/ppc_symbol.c`
Purpose: PowerPC relocation typing, ELF flag/tag checks, DT_PPC_GOT scanning, special-symbol validation, and PLT-mode detection. Important symbols: `ppc_reloc_simple_type`, `ppc_machine_flag_check`, `ppc_dynamic_tag_name/check`, helper `find_dyn_got`, `ppc_check_special_symbol`, `ppc_bss_plt_p`. Integration role: validates `_GLOBAL_OFFSET_TABLE_`, `_SDA_BASE_`, `_SDA2_BASE_`, and determines secure-PLT vs bss-PLT behavior. Risk is dependence on finding a valid `PT_DYNAMIC`/`SHT_DYNAMIC` section to validate GOT semantics.

## `sources/elfutils/backends/riscv64_corenote.c`
Purpose: 64-bit RISC-V corenote specialization by setting `BITS 64` and including the shared template. Integration role: reuses `riscv_corenote.c` for RV64 note layout. Risk/study note: all substantive behavior lives in the shared file.

## `sources/elfutils/backends/riscv_cfi.c`
Purpose: default DWARF CFI for RISC-V. Important symbols: `riscv_abi_cfi`, CFA on `r2`, RA `r1`, callee-saved integer `s*` and FP `fs*`, `data_alignment_factor = -4`. Integration role: unwind baseline for RISC-V backends. Risk is that hardcoded alignment factor and saved-register list must track ABI/XLEN conventions.

## `sources/elfutils/backends/riscv_corenote.c`
Purpose: shared RV32/RV64 Linux core-note mapping. Important config: `BITS` controls `ULONG`/UID/GID sizes, `prstatus_regs` treats `pr_reg[0]` as PC and maps `x1..x31` after it, and `PRSTATUS_REGS_SIZE` is `32 * (BITS/8)`. Integration role: provides `linux-core-note.c` with RISC-V register layout for both classes. Risk is that FP register notes are not modeled here.

## `sources/elfutils/backends/riscv_init.c`
Purpose: initializes the RISC-V backend and selects ABI-specific return-value logic for RV64 based on ELF flags. Important symbols: `riscv_init`, hook registrations, `eh->frame_nregs = 66`, RV64 core-note override, and dispatch to `riscv_return_value_location_lp64d/lp64f/lp64` depending on `EF_RISCV_FLOAT_ABI`. Integration role: central RISC-V backend policy point tying together relocation, disassembly, notes, machine flags, and calling convention variants; risk is direct access to `elf->state.elf64.ehdr->e_flags`, which assumes a fully initialized internal `Elf` layout.

## `sources/elfutils/backends/riscv_initreg.c`
Purpose: fetches live RISC-V registers from a Linux thread. Important symbols: `riscv_set_initial_registers_tid`, `PTRACE_GETREGSET` on `NT_PRSTATUS`, synthetic zero for `x0`, GPR load of `x1..x31`, and PC from `gregs[0]`. Integration role: seeds live-process state for unwinding/debugging. Risk is explicit lack of FP-register support.

## `sources/elfutils/backends/riscv_regs.c`
Purpose: names RISC-V integer and FP DWARF registers. Important symbols: `riscv_register_info`, ABI aliases (`zero`, `ra`, `sp`, `gp`, `tp`, `t*`, `s*`, `a*`, `ft*`, `fs*`, `fa*`) and class-dependent integer width. Integration role: register naming/type layer for RV32/RV64. Risk is limited range 0–63 while `frame_nregs` is 66, so extra frame registers are unnamed here.

## `sources/elfutils/backends/riscv_reloc.def`
Purpose: RISC-V relocation manifest. Important config: runtime relocations, branch/jump/call forms, HI20/LO12, TLS, arithmetic patch relocs, `RELAX`, compressed-instruction relocs, PC-relative widths, and ULEB128 edits. Integration role: basis for generated relocation support. Risk/study note: RISC-V relaxation-heavy toolchains make this file especially important for decoding post-link fixups.

## `sources/elfutils/backends/riscv_retval.c`
Purpose: implements RV64 LP64/LP64F/LP64D return-value ABI logic, including limited aggregate flattening. Important symbols: size helpers, `pass_in_gpr_lp64`, `pass_in_fpr_lp64f/d`, `pass_by_ref`, `flatten_aggregate_arg`, `pass_by_flattened_arg`, and dispatcher `riscv_return_value_location_lp64ifd`; dependencies are DWARF traversal plus ELF float-ABI flags. Integration role: most nuanced RISC-V ABI hook here, selecting GPR vs FPR returns based on scalar kind, float ABI, and simple struct flattening. Risk is intentionally incomplete flattening: only very simple one- or two-member homogeneous structs are handled.

## `sources/elfutils/backends/riscv_symbol.c`
Purpose: RISC-V relocation typing, flag validation, special-symbol handling, and naming of segment/section/dynamic tags. Important symbols: `riscv_reloc_simple_type`, `riscv_machine_flag_check`, `riscv_check_special_symbol`, `riscv_segment_type_name`, `riscv_section_type_name`, `riscv_dynamic_tag_name/check`. Integration role: validates `_GLOBAL_OFFSET_TABLE_` and `__global_pointer$`, and exposes RISC-V-specific ELF metadata names. Risk is narrow flag acceptance (`RVC` and float-ABI only) and linear section scanning for `.got` lookup.

## `sources/elfutils/backends/s390_cfi.c`
Purpose: default ABI CFI for s390/s390x. Important symbols: `s390_abi_cfi`, saved `r14`, `r6-r15`, and `f8-f15`, class-dependent data-alignment factor, `return_address_register = 14`. Integration role: baseline unwind rules for S/390. Risk is that CFA setup is assumed to come from each CIE and is not restated here.

## `sources/elfutils/backends/s390_corenote.c`
Purpose: shared s390/s390x Linux core-note mapping. Important config: `prstatus_regs` maps PSW mask/address, GPRs, and access registers; `fpregset_regs` reorders FPRs; extra items cover `orig_r2`, 32-bit high GPR halves, `last_break`, and `system_call`. Integration role: includes `linux-core-note.c` to decode several S/390-specific note types. Risk is layout complexity, especially the split handling of 32-bit high GPR halves that are exposed as separate items rather than merged registers.

## `sources/elfutils/backends/s390_init.c`
Purpose: initializes the s390 backend and switches certain behavior for 64-bit class. Important symbols: `s390_init`, generated reloc hooks, class-based choice of `s390x_core_note`, `frame_nregs = 32`, optional `normalize_pc` for 32-bit, `unwind`, and `sysvhash_entrysize` override for 64-bit. Integration role: central backend policy, especially for mixed s390/s390x quirks. Risk/study note: the comment says “based on arm_reloc.def”, which appears to be just a stale comment but is worth ignoring as nonfunctional noise.

## `sources/elfutils/backends/s390_initreg.c`
Purpose: fetches initial s390 register state from a live thread. Important symbols: `s390_set_initial_registers_tid`, `PTRACE_PEEKUSR_AREA`, `ptrace_area`, bulk loading of GPRs and FPRs, and `s390_normalize_pc` clearing bit 31 for ELF32. Integration role: seeds register state and normalizes 31-bit addressing semantics. Risk is reliance on big kernel/user struct compatibility and explicit truncation expectations for `-m31` processes running under s390x.

## `sources/elfutils/backends/s390_regs.c`
Purpose: register-name/type mapping for s390 DWARF 0–65. Important symbols: `s390_register_info`, names for GPRs, FPRs with nontrivial numbering permutation, control registers `c*`, access registers `a*`, and `pswm`/`pswa`. Integration role: essential metadata for notes and displays. Risk is the unusual FPR remapping logic, which is correct-looking but easy to misread during debugging.

## `sources/elfutils/backends/s390_reloc.def`
Purpose: s390 relocation manifest. Important config: classic direct/PC/GOT/PLT forms, 64-bit variants, GOTPLT/GOTENT families, extensive TLS relocations, and 20-bit forms. Integration role: relocation naming/validation generation for s390. Risk/study note: several entries are marked valid in `REL|EXEC|DYN`, so consumers should not assume a strict separation between static and runtime forms.

## `sources/elfutils/backends/s390_retval.c`
Purpose: computes S/390 return-value locations. Important symbols: `loc_intreg` (`r2/r3`), `loc_fpreg` (`f0`), `loc_aggregate` hidden-pointer in `r2`, and `s390_return_value_location`; dependencies include CU address-size lookup via `dwarf_diecu`. Integration role: chooses between FP, integer, or aggregate return rules with pointer width coming from CU address size. Risk is mix of `dwarf_attr` and `dwarf_attr_integrate` usage, which may matter when studying split DWARF/inlined attribute behavior.

## `sources/elfutils/backends/s390_symbol.c`
Purpose: simple relocation typing plus `_GLOBAL_OFFSET_TABLE_` special-case validation for s390. Important symbols: `s390_reloc_simple_type` and `s390_check_special_symbol`, which allows GOT symbols associated with `.got` or `.got.plt` so long as the value falls in `.got`. Integration role: supports relocation application and symbol sanity checks. Risk is linear section search and dependence on the `.got` range rather than the nominal defining section.

## `sources/elfutils/backends/s390_unwind.c`
Purpose: special fallback unwinder for s390 signal trampolines when CFI is absent. Important symbols: `s390_unwind`, instruction sniffing for `svc sigreturn/rt_sigreturn`, stack-frame layout parsing, restoration of PC/GPRs/FPRs, and `*signal_framep = true`. Integration role: highly specialized recovery path for signal frames, not ordinary frame-pointer chasing. Risk is kernel-layout sensitivity and explicit lack of support for “new-style RT frame”.

## `sources/elfutils/backends/s390x_corenote.c`
Purpose: 64-bit s390 core-note specialization by setting `BITS 64` and including the shared s390 template. Integration role: reuses `s390_corenote.c` for s390x. Risk/study note: all substantive register/note policy remains in the shared file.

## `sources/elfutils/backends/sh_corenote.c`
Purpose: SH Linux core-note register mappings. Important config: `prstatus_regs` covers `r0-r15`, `pc`, `pr`, `sr`, `gbr`, `mach`, `macl`; `PRSTATUS_REGSET_ITEMS` exposes `tra`; `fpregset_regs` maps `fr*`, `xf*`, `fpscr`, and `fpul`. Integration role: uses `linux-core-note.c` to describe SH core dumps. Risk is that offsets for FP registers are expressed as element counts, so this file is layout-sensitive and worth double-checking against kernel definitions.

## `sources/elfutils/backends/sh_init.c`
Purpose: initializes SH backend hooks. Important symbols: `sh_init`, relocation generation, and hook registration for relocation typing, GOTPC check, machine-flag check, core notes, register info, and return-value location. Integration role: minimal SH backend entry point. Risk is limited feature coverage: no CFI hook, initreg hook, or fallback unwind is visible here.

## `sources/elfutils/backends/sh_regs.c`
Purpose: names SH DWARF registers 0–103. Important symbols: `sh_register_info`, integer `r*`, system/control regs `pc`, `pr`, `sr`, `gbr`, `mach`, `macl`, `fpul`, `fpscr`, plus `fr*` and `xf*` FP banks. Integration role: shared metadata for displays and core-note decoding. Risk is sparse support with large gaps (e.g. 41–86 unused here), so consumers must tolerate unnamed register numbers.

## `sources/elfutils/backends/sh_reloc.def`
Purpose: SH relocation manifest. Important config: includes direct/relative code/data switch relocs, TLS families, GOT/PLT, and runtime relocations (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`). Integration role: generated relocation support for SH. Risk/study note: many relocations are linker-internal or compiler-generated (`USES`, `COUNT`, `CODE`, `DATA`, `LABEL`), so this table matters for tooling that needs to stay in sync with SH-specific relocation ecosystems.
