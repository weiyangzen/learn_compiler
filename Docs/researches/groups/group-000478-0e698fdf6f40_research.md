## `sources/binutils-gdb/include/bfdlink.h`
- Purpose and integration: core BFD linker interface header. It defines the linker’s public data model: symbol stripping/discard policies, link-hash entry/table types, the large `bfd_link_info` configuration struct, callback vtable `bfd_link_callbacks`, link-order records, and ELF version/dynamic-list helper structs. It is the contract between generic BFD link code, target backends, and the higher-level linker.
- Important symbols and risks: `bfd_link_hash_entry`/`bfd_link_hash_table` model symbol state and the undefined/common list; `bfd_link_info` carries many mutually interacting flags (`execstack` vs `noexecstack`, `optimize` vs `skip_optional`, unresolved-symbol policies, PE/ELF output knobs); `bfd_link_callbacks` is the error/reporting hook surface. Main risks are ABI-sensitive bitfields, stale `undefs` list entries until `bfd_link_repair_undef_list`, and many tri-state or backend-dependent fields whose invariants are documented only in comments.

## `sources/binutils-gdb/include/binary-io.h`
- Purpose and integration: portability shim for binary/text I/O mode handling, mainly for DOS/Windows-like environments. It normalizes `O_BINARY`, `O_TEXT`, `setmode`, `fileno`, and provides `SET_BINARY(fd)` for callers that need raw binary streams.
- Important symbols and risks: behavior depends on pre-including `<fcntl.h>` and `<stdio.h>`; platform branches cover MSC, BeOS, EMX/DJGPP/Cygwin. Main risks are include-order sensitivity, macro redefinition of `fileno`, and the DJGPP special case that avoids binary mode on ttys.

## `sources/binutils-gdb/include/cgen/basic-modes.h`
- Purpose and integration: portable CGEN integer mode typedefs. It maps mode names (`QI`, `HI`, `SI`, `DI`, plus unsigned forms) onto `<stdint.h>` fixed-width types so generated opcode/semantics code can use machine-independent names.
- Important symbols and risks: `MAKEDI(hi, lo)` constructs a 64-bit `DI` from 32-bit halves with sign extension on `hi`. The header is simple, but it assumes `int64_t`/`uint64_t` exist and that callers understand the signed cast behavior in `MAKEDI`.

## `sources/binutils-gdb/include/cgen/basic-ops.h`
- Purpose and integration: macro/inline semantics library for CGEN-generated interpreters and simulators. It supplies arithmetic, logical, compare, extend/truncate, rotate declarations, and subword extraction helpers for `BI/QI/HI/SI/DI`.
- Important symbols and risks: most ops are macros (`ADDQI`, `DIVSI`, `ZEXTQIDI`, etc.), with optional function-backed `DI` ops under `DI_FN_SUPPORT`; `SUBWORD*` helpers define endian-independent word numbering. Risks are classic macro hazards (argument side effects), reliance on caller-provided `BI`, and C signed-shift/overflow semantics leaking into architectural behavior if backends are not careful.

## `sources/binutils-gdb/include/cgen/bitset.h`
- Purpose and integration: declaration-only API for CGEN bitsets, represented as a byte string plus length. Used where generated opcode descriptions need compact set membership or union/intersection checks.
- Important symbols and risks: `CGEN_BITSET` stores `length` and `bits`; API covers creation, init, clear, add/set, compare, union, intersection, contains, and copy. Ownership/allocation rules are not described here, so callers must learn them from implementation.

## `sources/binutils-gdb/include/coff/aarch64.h`
- Purpose and integration: AArch64 PE/COFF target customization for BFD. It specializes generic COFF definitions with machine magic, PE optional-header magic, relocation record layout, and the Microsoft ARM64 relocation constants.
- Important symbols and risks: `AARCH64MAGIC`, `BADMAG`, `IMAGE_NT_OPTIONAL_HDR64_MAGIC`, `struct external_reloc`, and `IMAGE_REL_ARM64_*`. It depends on `coff/external.h` and the `L_LNNO_SIZE` / `INCLUDE_COMDAT_FIELDS_IN_AUXENT` preconfiguration. Risk is tight coupling to PE/COFF ABI details and the global `BADMAG` override pattern.

## `sources/binutils-gdb/include/coff/alpha.h`
- Purpose and integration: Alpha ECOFF external-format header. It defines Alpha-specific file, optional, section, relocation, and debug-symbol external layouts used by swapping/parsing code.
- Important symbols and risks: `ALPHA_ECOFF_BADMAG`, custom 64-bit `external_filehdr`/`external_aouthdr`/`external_scnhdr`, packed relocation bit masks, relocation enums like `ALPHA_R_GPRELHIGH`, and many debug-record layouts (`hdr_ext`, `fdr_ext`, `pdr_ext`, `sym_ext`, `ext_ext`, `opt_ext`). It depends on `coff/ecoff.h`; the relocation macros explicitly assume little-endian Alpha, and the bit packing is dense and easy to mishandle.

## `sources/binutils-gdb/include/coff/arm.h`
- Purpose and integration: ARM COFF/PE target header. It adds ARM-specific file-flag semantics, accepted magic numbers, NT defaults, and relocation record layout.
- Important symbols and risks: `F_INTERWORK`, APCS/float/PIC flags, `ARMMAGIC` plus PE/Thumb/ARMv7 magics, `ARMBADMAG`, and `struct external_reloc` with a WinCE/non-WinCE shape switch. Risks are duplicated flag names with different comments/meanings, invented legacy magic numbers, and target behavior changing under `ARM_WINCE`.

## `sources/binutils-gdb/include/coff/ecoff.h`
- Purpose and integration: target-independent ECOFF glue for BFD. It centralizes ECOFF magics, special sections/flags, stab helpers, AUX access macros, and the major in-memory interfaces for ECOFF debug info reading, line lookup, and swap operations.
- Important symbols and risks: `MIPS_MAGIC_*`, `ALPHA_MAGIC*`, section-type constants, `AUX_GET_*`/`AUX_PUT_*`, `struct ecoff_debug_info`, `struct ecoff_find_line`, and `struct ecoff_debug_swap`. It depends on `coff/sym.h` plus BFD byte-swap helpers. Risks come from raw external buffers stored as `void *`/`unsigned char *`, target-specific size/function tables that must match exact on-disk layouts, and comments indicating some link-time fields are transitional.

## `sources/binutils-gdb/include/coff/external.h`
- Purpose and integration: generic external COFF record definitions used by many targets. It provides baseline on-disk structs for file headers, optional headers, section headers, line numbers, symbols, and aux entries, with compile-time hooks to suppress or customize pieces.
- Important symbols and risks: `FILHDR`, `AOUTHDR`, `SCNHDR`, `LINENO`, `SYMENT`, `AUXENT`, plus size macros like `FILHSZ`, `SCNHSZ`, `SYMESZ`, `AUXESZ`. It depends on caller-defined knobs such as `L_LNNO_SIZE`, `INCLUDE_COMDAT_FIELDS_IN_AUXENT`, and `DO_NOT_DEFINE_*`. Main risk is that inclusion contracts are strict: wrong predefines produce structurally wrong ABI definitions.

## `sources/binutils-gdb/include/coff/i386.h`
- Purpose and integration: i386-specific COFF/PE header layered on `coff/x86.h`. It defines accepted machine magics and i386 relocation numbers.
- Important symbols and risks: `I386MAGIC`, `I386PTXMAGIC`, `I386AIXMAGIC`, `LYNXCOFFMAGIC`, OS-specific `.NET` machine overrides, `I386BADMAG`, and reloc enums such as `R_DIR32` and `R_PCRLONG`. Broad magic acceptance increases parser compatibility but also widens the format surface.

## `sources/binutils-gdb/include/coff/ia64.h`
- Purpose and integration: IA-64 COFF/PE target header. It overrides the generic optional header, defines IA-64/PE magics, NT defaults, and a 10-byte relocation format.
- Important symbols and risks: `DO_NOT_DEFINE_AOUTHDR`, custom `AOUTHDR`, `IA64MAGIC`, `PE32MAGIC`, `PE32PMAGIC`, and `struct external_reloc`. The optional-header layout changes under `BFD64`, so swap code must match the build configuration exactly.

## `sources/binutils-gdb/include/coff/internal.h`
- Purpose and integration: BFD’s canonical in-memory COFF/PE/XCOFF/ECOFF representation layer. It defines internal file/optional/section/symbol/aux/reloc structs, COFF storage classes and type macros, PE directory/debug records, and PE/XCOFF/ECOFF-specific internal extensions.
- Important symbols and risks: `internal_filehdr`, `internal_aouthdr`, `internal_scnhdr`, `internal_syment`, `internal_auxent`, `internal_reloc`, `IMAGE_DATA_DIRECTORY`, and many storage-class/type constants (`C_EXT`, `DT_PTR`, `SYM_V_*`). This is an ABI-heavy header: unions mix serialized values with host pointers, many fields are target-overloaded, and some flags alias across ecosystems (`F_SHROBJ`/`F_DLL`).

## `sources/binutils-gdb/include/coff/loongarch64.h`
- Purpose and integration: LoongArch64 PE/COFF customization, closely paralleling the modern 64-bit PE target headers. It sets machine magic, NT defaults, and a 14-byte relocation record with an extra offset field.
- Important symbols and risks: `LOONGARCH64MAGIC`, `BADMAG`, `IMAGE_NT_OPTIONAL_HDR64_MAGIC`, `_LIT`, and `struct external_reloc`. The file is mostly policy/constants; risk is duplication-driven drift versus other 64-bit PE headers.

## `sources/binutils-gdb/include/coff/mcore.h`
- Purpose and integration: Motorola MCore COFF/PE ABI definitions. It supplies magic numbers, PE defaults, relocation constants, and the MCore relocation record layout.
- Important symbols and risks: `MCOREMAGIC`, `IMAGE_REL_MCORE_*`, `PEMCORE`, and 14-byte `external_reloc`. The content is straightforward, but the guard name `_COFF_MORE_H` looks like a typo/copy artifact, which is a study note when searching for duplicate include issues.

## `sources/binutils-gdb/include/coff/mips.h`
- Purpose and integration: MIPS ECOFF target header. It defines MIPS-specific optional header, packed relocation encoding, stab aliases, and the external debug-record layouts used by ECOFF swap/debug code.
- Important symbols and risks: `MIPS_ECOFF_BADMAG`, `struct external_reloc` with packed `r_bits`, `RELOC_BITS*` masks, `MIPS_R_*` relocations, and MIPS-specific `hdr_ext`/`fdr_ext`/`pdr_ext`/`sym_ext`/`ext_ext`/`opt_ext`. The packed relocation encoding is subtle, and `MIPS_R_PCREL16` is documented as internal-only, so consumers should not treat it as a normal file-format relocation.

## `sources/binutils-gdb/include/coff/msdos.h`
- Purpose and integration: DOS/NE/LX/PE signature and DOS-stub external header definitions. PE readers use it to parse the MZ stub and locate `e_lfanew`.
- Important symbols and risks: `IMAGE_DOS_SIGNATURE`, `IMAGE_NT_SIGNATURE`, `struct external_DOS_hdr`, and `DOS_HDR_SIZE`. The struct includes the DOS message/stub bytes, not just the strict DOS header prefix, so offset calculations must use the provided macro.

## `sources/binutils-gdb/include/coff/pe.h`
- Purpose and integration: PE/PE+ external-format definitions on top of COFF. It covers PE file/dll/section flags, machine/subsystem ids, long filenames, combined DOS+NT headers, PE32/PE32+ optional headers, bigobj records, x64 unwind metadata, and CodeView debug records.
- Important symbols and risks: `IMAGE_FILE_*`, `IMAGE_DLL_*`, `IMAGE_SCN_*`, `external_PEI_*hdr`, `PEAOUTHDR`, `PEPAOUTHDR`, bigobj `external_ANON_OBJECT_HEADER_BIGOBJ`, unwind structs like `pex64_unwind_info`, and `CV_INFO_PDB70`/`PDB20`. This header mirrors a large Microsoft ABI surface; field widths, packing, and PE32 vs PE32+ differences are all critical.

## `sources/binutils-gdb/include/coff/riscv64.h`
- Purpose and integration: RISC-V64 PE/COFF customization. It defines the machine magic, NT defaults, `_LIT`, and a 14-byte relocation record with explicit swap hooks for the offset field.
- Important symbols and risks: `RISCV64MAGIC`, `BADMAG`, `struct external_reloc`, `SWAP_IN_RELOC_OFFSET`, and `SWAP_OUT_RELOC_OFFSET`. The explicit swap macros signal that generic COFF relocation swapping is insufficient for this target.

## `sources/binutils-gdb/include/coff/rs6000.h`
- Purpose and integration: 32-bit XCOFF external-format header for RS/6000/AIX. It defines file/optional/section/symbol/aux/relocation layouts, loader-section records, exception-table entries, and some core-file structures.
- Important symbols and risks: `U802*MAGIC`, large `AOUTHDR` with TOC/section-number fields, `external_ldhdr`/`external_ldsym`/`external_ldrel`, and `external_core_dumpx`. XCOFF overloads aux entries and section semantics heavily; this header is more than plain COFF and must be read with loader/XCOFF context in mind.

## `sources/binutils-gdb/include/coff/rs6k64.h`
- Purpose and integration: 64-bit XCOFF external-format header. It is the widened counterpart to `rs6000.h`, with 64-bit addresses/offsets and different aux/loader record layouts.
- Important symbols and risks: `U803XTOCMAGIC`, `U64_TOCMAGIC`, 64-bit `AOUTHDR`, 72-byte section header, XCOFF64 aux variants with `_AUX_*` tags, and 64-bit loader records. Mixed 64-bit/32-bit field packing and split low/high section-length encoding in aux records are the main implementation hazards.

## `sources/binutils-gdb/include/coff/sh.h`
- Purpose and integration: Renesas SH COFF/PE target header. It defines accepted SH magics, PE defaults, relocation record layout, and a wide set of SH relocation and linker-relaxation pseudo-relocation types.
- Important symbols and risks: `SH_ARCH_MAGIC_*`, `SHBADMAG`, `struct external_reloc`, and relocation enums such as `R_SH_SWITCH*`, `R_SH_USES`, `R_SH_COUNT`, `R_SH_ALIGN`, `R_SH_CODE`, and `R_SH_LABEL`. Several relocations are linker-internal relaxation markers rather than normal fixups, so treating them uniformly would be wrong.

## `sources/binutils-gdb/include/coff/sym.h`
- Purpose and integration: in-memory definition of the MIPS/Third Eye ECOFF symbol/debug model. It defines the semantic objects used by ECOFF readers/writers: symbolic header, file/procedure descriptors, symbols, externals, type info, aux entries, optimization records, and file indirection.
- Important symbols and risks: `HDRR`, `FDR`, `PDR`, `SYMR`, `EXTR`, `TIR`, `RNDXR`, `AUXU`, `OPTR`, and extensive comments describing encounter order and field meaning. The design relies heavily on bitfields and historical `long`/`bfd_vma` sizing, so host ABI assumptions and swap correctness matter.

## `sources/binutils-gdb/include/coff/symconst.h`
- Purpose and integration: constants for the ECOFF symbol/debug ABI described in `sym.h`. It provides numeric codes for glevels, language ids, storage classes, symbol types, type qualifiers, basic types, and some optimization codes.
- Important symbols and risks: `magicSym`/`magicSym2`, `lang*`, `sc*`, `st*`, `tq*`, and `bt*`. The explicit `langStdc` / `langCplusplus` collision is a notable compatibility hazard.

## `sources/binutils-gdb/include/coff/ti.h`
- Purpose and integration: generic TI COFF framework, intended to be customized by target headers before inclusion. It defines TI file headers, COFF0/1/2 versioning, section-header version differences, alignment/page hooks, TI symbol adjustments, and TI relocation formats.
- Important symbols and risks: required predefines `TI_TARGET_ID`, `TICOFF_TARGET_ARCH`, `OCTETS_PER_BYTE_POWER`; version macros `COFF0_P`/`COFF2_P`; `COFF_ADJUST_*` hooks; section-size/page macros; and TI relocations like `R_PARTLS16`. This header is macro-driven and fragile: wrong target predefines or wrong COFF version assumptions produce structurally incorrect parsing/writing.

## `sources/binutils-gdb/include/coff/tic30.h`
- Purpose and integration: TMS320C30 target-specific COFF header using the generic external COFF records. It mainly contributes the machine magic and relocation format/constants.
- Important symbols and risks: `TIC30MAGIC`, 16-byte `external_reloc`, and `R_TIC30_*` relocation codes. Comments mention z8k in one place, which looks like copied legacy text rather than target-specific guidance.

## `sources/binutils-gdb/include/coff/tic4x.h`
- Purpose and integration: thin TIC4X/TIC3X customization layer over `coff/ti.h`. It sets target id, octets-per-byte, banked howto offset, default COFF version, and target-machine selection based on `F_VERS`.
- Important symbols and risks: `TIC4X_TARGET_ID`, `HOWTO_BANK`, `TICOFF_TARGET_MACHINE_GET`, and `TICOFF_TARGET_MACHINE_SET`. Machine identity is inferred from a file-flag bit, so incorrect flag propagation will misclassify tic3x vs tic4x objects.

## `sources/binutils-gdb/include/coff/tic54x.h`
- Purpose and integration: TIC54x/TIC5x customization layer over `coff/ti.h`. It sets target ids, chooses COFF1 for compatibility, and adds page-encoding macros used by GDB/BFD for program/data/I/O address spaces.
- Important symbols and risks: `PG_PROG`, `PG_DATA`, `PG_IO`, `PAGE_MASK`, `ADDR_MASK`, `PG_TO_FLAG`, `FLAG_TO_PG`, and `NEEDS_PAGE(C_EXT)`. Address values can carry page metadata in upper bits, so callers must mask/unmask carefully.

## `sources/binutils-gdb/include/coff/x86.h`
- Purpose and integration: shared COFF/PE base for i386 and AMD64. It includes generic external COFF structs, sets line/AUX configuration, defines PE defaults, a common relocation record, and the `.NET` machine override XOR constants.
- Important symbols and risks: `COFF_PAGE_SIZE`, `IMAGE_FILE_MACHINE_NATIVE_*_OVERRIDE`, and 10-byte `external_reloc`. It is mostly shared policy/constants, but the native-override machine numbers are easy to miss when auditing magic checks.

## `sources/binutils-gdb/include/coff/x86_64.h`
- Purpose and integration: AMD64-specific COFF/PE header layered on `coff/x86.h`. It adds AMD64 machine magics, PE+ magic, and AMD64 relocation enums.
- Important symbols and risks: `AMD64MAGIC`, OS-specific override magics, `AMD64BADMAG`, `IMAGE_NT_OPTIONAL_HDR64_MAGIC`, `R_AMD64_*`, and restated legacy i386 relocation ids. It mixes AMD64 and i386 relocation namespaces in one file; `R_AMD64_PCRQUAD` is explicitly noted as nonstandard/internal.
