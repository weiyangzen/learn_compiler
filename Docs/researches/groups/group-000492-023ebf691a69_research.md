## `sources/binutils-gdb/include/vms/egsd.h`
- Purpose: defines the on-disk envelope for Alpha VMS Extended Global Symbol Directory records plus the per-entry prefix.
- Important symbols: `EGSD__C_*` enumerates entry kinds (`PSC`, `SYM`, `IDC`, `SPSC`, `SYMV`, `SYMM`, `SYMG`); `EGSD__K/C_ENTRIES` encode the byte offset of the first entry.
- Data model: `struct vms_egsd` is a record header (`rectyp`, `recsiz`, 4-byte alignment pad) followed by variable entries; `struct vms_egsd_entry` gives the common two-field entry prefix (`gsdtyp`, `gsdsiz`).
- Integration role: other VMS symbol/psect record structs in this directory are the payloads identified by `gsdtyp`.
- Risks/study notes: all numeric fields are raw byte arrays, so callers must do explicit endianness/width conversion; layout depends on external record parsing rather than `sizeof`.

## `sources/binutils-gdb/include/vms/egst.h`
- Purpose: declares the external layout of an Extended Global Symbol Definition variant used for GST-style symbol records.
- Important symbols: `struct vms_egst` embeds `struct vms_egsy header`, then stores `value`, two linkage-pair-like fields `lp_1`/`lp_2`, `psindx`, and a length-prefixed fixed-capacity name.
- Dependencies: requires `struct vms_egsy` from `egsy.h`, but this header does not include it; build correctness depends on include order or umbrella headers.
- Integration role: likely one concrete EGSD/EGST payload used by BFD VMS readers when materializing symbol table records.
- Risks/study notes: the `namlng` + `name[31]` convention implies variable logical length inside a fixed ABI slot; consumers must not assume NUL termination.

## `sources/binutils-gdb/include/vms/egsy.h`
- Purpose: provides the common external prefix for extended symbol records plus the bit definitions for symbol flags.
- Important symbols: `EGSY__W_FLAGS` gives the offset of `flags`; `EGSY__V_*` defines semantic bits such as `WEAK`, `DEF`, `REL`, `COMM`, `NORM`, and `QUAD_VAL`.
- Data model: `struct vms_egsy` contains entry type/size, one-byte data type, one-byte pad, then `flags[2]`.
- Integration role: reused as the header in `egst.h`, `esdf.h`, and `esrf.h`, so it is the shared ABI surface for several symbol record variants.
- Risks/study notes: several flags are marked reserved; code should preserve unknown bits when rewriting records.

## `sources/binutils-gdb/include/vms/eiaf.h`
- Purpose: describes the fixed header of the Extended Image Activator Fixup section in Alpha VMS images.
- Important symbols: `struct vms_eiaf` is a table of offsets and counts for relocation/fixup substreams: `qrelfixoff`, `ldotadroff`, `codeadroff`, `lpfixoff`, `chgprtoff`, `shlstoff`, `lppsbfixoff`, plus counts like `shrimgcnt`.
- Integration role: this is a directory record for later fixup payloads rather than the payloads themselves; loaders/linkers use it to locate subordinate sections.
- Dependencies: no C-level dependencies besides standard integer storage; semantic dependencies are other VMS records such as shareable image lists and protection-change entries.
- Risks/study notes: mixed 4-byte and 8-byte raw fields mean readers must distinguish RVAs/offsets/links carefully; typoed comments (`quardword`) indicate comments are not a reliable specification source.

## `sources/binutils-gdb/include/vms/eicp.h`
- Purpose: defines the external format for an Extended Image section Change Protection entry.
- Important symbols: `struct vms_eicp` has `baseva[8]`, `size[4]`, and `newprt[4]`.
- Integration role: referenced conceptually by `eiaf.h` through `chgprtoff`; this is one of the fixup/control payload types in image activation data.
- Dependencies: protection values are likely interpreted via `prt.h`, though this header does not include it.
- Risks/study notes: `newprt` is just a raw 32-bit field here; permission semantics live elsewhere, so decoding code must map it explicitly.

## `sources/binutils-gdb/include/vms/eidc.h`
- Purpose: models the “Ident Consistency check” external record.
- Important symbols: `struct vms_eidc` contains record header fields, a 4-byte `flags`, and a trailing variable-length `name[1]`; macros define flag bit layout such as `EIDC__V_BINIDENT`, `EIDC__V_IDMATCH_*`, `EIDC__V_ERRSEV_*`.
- Integration role: `EGSD__C_IDC` in `egsd.h` names this as one EGSD entry type.
- Dependencies: variable trailing content may encode entity name, object name, and ident string in ASCIC or binary form depending on flags.
- Risks/study notes: this is a classic flexible-array pre-C99 pattern; consumers must size from record length, not `sizeof(struct vms_eidc)`.

## `sources/binutils-gdb/include/vms/eiha.h`
- Purpose: defines the Extended Image Activation subrecord containing transfer addresses and optional shared-image initialization entry.
- Important symbols: `struct vms_eiha` stores a `size`, four transfer-address pairs split into low/high 32-bit words, and optional `inishr` address fields.
- Integration role: `eihd.h` points to activation data via `activoff`; this header describes one such payload.
- Dependencies: the `EIHD__M_INISHR` flag in `eihd.h` controls whether `inishr` is meaningful.
- Risks/study notes: 64-bit addresses are represented as paired 32-bit fields rather than a single 8-byte array, so code must reconstruct them consistently.

## `sources/binutils-gdb/include/vms/eihd.h`
- Purpose: main Alpha VMS Extended Image Header definition; this is the top-level table of contents for image metadata.
- Important symbols: `struct vms_eihd` includes offsets to ISD, activation data, symbols/debug data, ident, patch data, extended fixups, and no-optimize psect table; also image type/subtype, privilege mask, header block count, linker flags, symbol vector size, and alias.
- Configuration constants: `EIHD__K_MAJORID/MINORID`, image type codes (`EXE`, `LIM`), subtype codes (`NATIVE`, `CLI`), linker flags `EIHD__M_*`, and selected field offsets (`EIHD__L_*`, `EIHD__Q_*`, `EIHD__C_LENGTH`).
- Integration role: central dispatcher tying together `eisd.h`, `eiha.h`, `eihs.h`, `eihi.h`, `eiaf.h`, and possibly `eihvn.h`.
- Risks/study notes: comment notes that some headers may omit `ext_fixup_off` and following fields, so parsers need version/length-aware bounds checking instead of assuming full struct availability.

## `sources/binutils-gdb/include/vms/eihi.h`
- Purpose: external format of Extended Image Identification data.
- Important symbols: version constants `EIHI__K_MAJORID`/`MINORID`; `struct vms_eihi` contains link time plus fixed-width image/linker/build identity strings.
- Integration role: `eihd.h` exposes `imgidoff`, which likely targets this structure.
- Dependencies: none at C level; semantic consumers need VMS timestamp/string conventions.
- Risks/study notes: names/IDs are fixed-width byte arrays, not guaranteed NUL-terminated C strings.

## `sources/binutils-gdb/include/vms/eihs.h`
- Purpose: external layout for the image symbols/debug table locator block.
- Important symbols: version constants and `struct vms_eihs` fields for VBN/size pairs of DST, GST, and DMT; offset macros `EIHS__L_*` provide fixed byte positions.
- Integration role: `eihd.h` points to symbol/debug data via `symdbgoff`; this structure is the directory for those tables.
- Risks/study notes: comments contain a small typo (“symtol”), but field names are clear; loaders must treat VBN and byte counts separately.

## `sources/binutils-gdb/include/vms/eihvn.h`
- Purpose: defines version/subsystem metadata structures for extended image headers.
- Important symbols: `struct vms_eihvn` exposes a 32-bit `subsystem_mask`; `struct vms_eihvn_subversion` stores `minor` and `major` as 16-bit byte arrays; `EIHVN__*_BIT` names subsystem bit positions.
- Integration role: likely associated with `version_array_off` in `eihd.h`, though that connection is only implied by naming.
- Risks/study notes: this file provides only bit indices, not masks; callers must shift explicitly and keep bit numbering stable.

## `sources/binutils-gdb/include/vms/eisd.h`
- Purpose: external format for Extended Image Section Descriptors, including both normal and global-section variants.
- Important symbols: flag bits `EISD__M_*`, length constants (`EISD__K_LEN`, `EISD__K_MAXLENGLBL`, `EISD__K_GBLNAMLEN`), version constants, match-control enums, section-type enums, and byte-offset macros.
- Data model: `struct vms_eisd` covers header/version, section size, virtual address, flags, VBN, control bytes, then optional global-section metadata `ident` and `gblnam`.
- Integration role: `eihd.isdoff` presumably points to a list of these descriptors; `internal.h` mirrors this file in parsed host-endian form.
- Risks/study notes: one struct represents multiple logical lengths, so consumers must use `eisdsize`/record type rather than assuming the trailing global-section fields are always present.

## `sources/binutils-gdb/include/vms/emh.h`
- Purpose: defines Extended Module Header record types and common record prefixes for VMS object files.
- Important symbols: `EMH__C_*` enumerates header subtypes (`MHD`, `LNM`, `SRC`, `TTL`, etc.); `struct vms_emh_common` provides `(rectyp,size,subtyp)`; `struct vms_emh_mhd` adds structure level, architecture IDs, and record size; object limits are encoded in `EOBJ__C_*`.
- Integration role: pairs with `eobjrec.h` record-type constants for EVAX object modules.
- Dependencies: no direct includes, but semantics align with object record parsing in other VMS headers.
- Risks/study notes: several payloads are only documented in comments as trailing ASCIC strings; parsers need subtype-aware variable-length decoding.

## `sources/binutils-gdb/include/vms/eobjrec.h`
- Purpose: top-level record type definitions for EVAX/extended object records.
- Important symbols: `EOBJ__C_*` assigns numeric record types for module header, end-of-module, GSD, text/relocation, debugger info, and traceback.
- Data model: `struct vms_eobjrec` is the common 4-byte prefix with `rectyp` and `size`; a disabled `subtyp` field suggests some record classes extend the common prefix.
- Integration role: this is the entry point for dispatching to `emh.h`, `egsd.h`, `etir.h`, and other VMS object record payloads.
- Risks/study notes: comments have several spelling errors, but numeric codes are the real ABI; subtype handling is intentionally omitted from the base struct.

## `sources/binutils-gdb/include/vms/esdf.h`
- Purpose: external layout for an Extended GSD Global Symbol Definition.
- Important symbols: `struct vms_esdf` embeds `vms_egsy`, then stores `value`, `code_address`, `ca_psindx`, `psindx`, and a fixed-capacity name; `ESDF__B_NAMLNG` gives the byte offset of `namlng`.
- Dependencies: requires `struct vms_egsy` from `egsy.h`, but does not include it directly.
- Integration role: concrete symbol-definition payload under the EGSD record family.
- Risks/study notes: dual psect indices (`ca_psindx` and `psindx`) imply separate addressing contexts; misuse would silently corrupt relocation/symbol interpretation.

## `sources/binutils-gdb/include/vms/esdfm.h`
- Purpose: defines the masked-version variant of extended symbol definition records.
- Important symbols: `struct vms_esdfm` duplicates the common symbol header fields inline, then adds `value`, `psindx`, `version_mask`, and name storage.
- Integration role: matches `EGSD__C_SYMM` from `egsd.h`.
- Dependencies: semantically close to `egsy.h`, but notably does not reuse `struct vms_egsy`; layout compatibility is maintained manually.
- Risks/study notes: duplicated header fields increase drift risk if the base symbol header ever changes.

## `sources/binutils-gdb/include/vms/esdfv.h`
- Purpose: defines the vectored-symbol variant of extended symbol definition records.
- Important symbols: `struct vms_esdfv` mirrors `esdfm.h` but replaces `version_mask` with `vector`.
- Integration role: corresponds to `EGSD__C_SYMV` in `egsd.h`.
- Dependencies: same manual duplication of the common symbol header as `esdfm.h`.
- Risks/study notes: because `vector` is only a raw 32-bit field here, the meaning of the vector entry/index must be resolved in higher-level code.

## `sources/binutils-gdb/include/vms/esgps.h`
- Purpose: external format of Extended Shared Program Section definitions.
- Important symbols: `struct vms_esgps` stores psect alignment, flags, allocation length, image offset base, symbol-vector offset/value, and a name; `ESGPS__V_*` defines psect attribute bits such as `LIB`, `REL`, `GBL`, `SHR`, `EXE`, `WRT`, `ALLOC_64BIT`.
- Integration role: corresponds to `EGSD__C_SPSC` in `egsd.h` and models shareable-image psect metadata.
- Risks/study notes: comments say these flags are “the same as EGPS flags”, so this file depends on an external convention not restated here; readers should preserve unknown bits.

## `sources/binutils-gdb/include/vms/esrf.h`
- Purpose: external layout for an Extended GSD Global Symbol Reference.
- Important symbols: `struct vms_esrf` is just `vms_egsy header` plus `namlng` and `name[31]`; `ESRF__B_NAMLNG` gives the field offset.
- Dependencies: requires `egsy.h` definitions via include order.
- Integration role: symbol-reference counterpart to the definition records in `esdf*.h`.
- Risks/study notes: minimal payload means almost all semantics live in `header.flags` and the symbol name.

## `sources/binutils-gdb/include/vms/etir.h`
- Purpose: defines the opcode space for Extended Text Information and Relocation records.
- Important symbols: large constant families for stack (`ETIR__C_STA_*`), store (`STO_*`), operate (`OPR_*`), control (`CTL_*`), and store-conditional (`STC_*`) commands; `ETIR__C_HEADER_SIZE` fixes command header size.
- Data model: `struct vms_etir` is the ETIR record prefix with `rectyp` and `size`.
- Integration role: `EOBJ__C_ETIR` in `eobjrec.h` routes object text/relocation records to this command stream; assemblers/linkers interpret the embedded mini-IR.
- Risks/study notes: this is an interpreter-style ABI surface; correctness depends on exact opcode numbers and stack semantics, which are only named here, not structurally encoded.

## `sources/binutils-gdb/include/vms/internal.h`
- Purpose: host-endian/internal representations for selected VMS image-section descriptors.
- Important symbols: `struct vms_internal_eisd`, `vms_internal_gbl_eisd`, and linked-list wrapper `vms_internal_eisd_map`.
- Dependencies: uses BFD types `bfd_vma` and `file_ptr` without including their definitions, so this header assumes inclusion from BFD-aware translation units.
- Integration role: bridges raw `eisd.h` records into parsed forms used by BFD logic, including output-file position tracking through `file_pos`.
- Risks/study notes: only EISD has an internal mirror here; other VMS records remain external-layout-only, so format conversion logic is probably uneven across record families.

## `sources/binutils-gdb/include/vms/lbr.h`
- Purpose: comprehensive external-format definitions for Alpha/IA-64/VAX VMS libraries and their indexes.
- Important symbols: library type constants `LBR__C_TYP_*`, version/sanity constants (`LHD_SANEID*`, `LBR_MAJORID`, `LBR_ELFMAJORID`), and many record structs: `vms_lhd`, `vms_idd`, `vms_indexdef`, `vms_rfa`, `vms_idx`, `vms_elfidx`, `vms_lhs`, `vms_lns`, `vms_datadef`, `vms_kbn`, `vms_mhd`, `vms_luh`, `vms_luhdef`, `vms_leh`.
- Integration role: this header is the ABI map for library archive readers/writers, including classic and ELF-era index formats.
- Dependencies: internal cross-struct dependencies are dense, especially `vms_rfa` as the common location reference and ELF index flags like `ELFIDX__LISTRFA` that redirect to list-head/list-node records.
- Risks/study notes: many records use variable-length trailing data or chained RFAs; parsers need careful bounds checks, recursion/chain limits, and version-specific decoding.

## `sources/binutils-gdb/include/vms/prt.h`
- Purpose: enumerates VMS protection encodings.
- Important symbols: `PRT__C_*` maps small integers to access policies from `NA` through combinations like `URKW` and `UR`.
- Integration role: intended for fields such as `vms_eicp.newprt`, though no direct include ties them together.
- Risks/study notes: values are ordinal constants, not bitmasks; treating them as flags would be wrong.

## `sources/binutils-gdb/include/vms/shl.h`
- Purpose: external format of a shareable-image list entry.
- Important symbols: `struct vms_shl` stores base VA, pointer back to corresponding SHL entry, GSMATCH `ident`, permanent context, size, flags, in-memory control-block address, and a fixed-width image name.
- Integration role: `eiaf.shlstoff`/`shrimgcnt` likely locate an array of these records during image activation.
- Risks/study notes: `size` in-record suggests format extensibility; readers should not assume the struct is frozen at compile-time size.

## `sources/binutils-gdb/include/vtv-change-permission.h`
- Purpose: GCC support header for changing permissions on VTV-related memory, likely vtable verification tables.
- Important symbols: permission mode constants `__VLTP_READ_ONLY` and `__VLTP_READ_WRITE`; function declaration `__VLTChangePermission(int)`; platform-selected `VTV_PAGE_SIZE`.
- Dependencies: only conditional preprocessor environment (`BIG_PAGE_SIZE`, Solaris SPARC, `__loongarch_lp64`, C++).
- Integration role: this is a narrow ABI contract between generated/runtime code and a permission-changing implementation.
- Risks/study notes: page-size selection is compile-time and incomplete; LoongArch comment explicitly says only default 16 KiB is supported, so runtime mismatch is a real hazard.

## `sources/binutils-gdb/include/xregex.h`
- Purpose: namespace-isolating wrapper that renames public regex symbols before including a vendored regex API header.
- Important symbols: macro remaps of `regcomp`, `regexec`, `re_search`, `re_syntax_options`, etc. to `x*` names; defines `_REGEX_RE_COMP` before including `xregex2.h`.
- Dependencies: entirely depends on `xregex2.h` for the actual API and types.
- Integration role: avoids symbol collisions with system `regex.h` or other regex implementations while keeping the glibc-style interface.
- Risks/study notes: macro renaming is global for the including translation unit; include ordering with system regex headers matters.

## `sources/binutils-gdb/include/xregex2.h`
- Purpose: full regex API/types header derived from glibc’s regex interface, used as the renamed backend behind `xregex.h`.
- Important symbols: syntax bitmask API (`RE_*`, `RE_SYNTAX_*`), POSIX compile/exec flags (`REG_*`), error enum `reg_errcode_t`, core structs `re_pattern_buffer`, `re_registers`, `regmatch_t`, and the full function prototype set (`re_*`, `reg*`).
- Dependencies: conditionally includes `<stddef.h>` on VMS when POSIX headers do not provide `size_t`; otherwise expects `<sys/types.h>` from callers per POSIX.
- Integration role: shared regex ABI for components that want a bundled implementation independent of libc naming.
- Risks/study notes: this header mixes GNU and POSIX interfaces, plus many conditional compiler-compatibility macros; consumers need to understand whether they are using the renamed `xregex.h` path or raw `xregex2.h`.

## `sources/binutils-gdb/include/xtensa-config.h`
- Purpose: fixed compile-time Xtensa HAL configuration for one default target profile.
- Important symbols: many `XCHAL_*`/`XSHAL_*` macros describing ISA features, cache sizes, MMU/debug availability, instruction size, and ABI choice.
- Integration role: consumers can compile against a concrete target without runtime configuration, using the same macro names as the Xtensa HAL.
- Dependencies: none beyond preprocessor; values are hard-coded here.
- Risks/study notes: this is static and target-specific. It is easy for it to diverge from actual hardware/plugin configs, which is exactly what `xtensa-dynconfig.h` seems designed to avoid.

## `sources/binutils-gdb/include/xtensa-dynconfig.h`
- Purpose: runtime-configurable replacement/extension for Xtensa HAL macros, with versioned config structs.
- Important symbols: config structs `xtensa_config_v1`..`v4`, loader/accessor functions (`xtensa_load_config`, `xtensa_get_config_vN`), and two modes:
  - `XTENSA_CONFIG_DEFINITION`: default missing macros, emit constant config instances, expose entry-list macros.
  - normal include mode: redefine `XCHAL_*`/`XSHAL_*` macros to field reads from `xtensa_get_config_vN()`.
- Integration role: lets gcc/binutils share a stable macro interface while sourcing values dynamically from named configs/plugins.
- Risks/study notes: versioning discipline is documented in comments and is central; adding fields to an existing struct would break ABI assumptions, so new versions must be appended.

## `sources/binutils-gdb/include/xtensa-isa-internal.h`
- Purpose: private/internal data structures backing the public Xtensa ISA library API.
- Important symbols: flag bits for operands/opcodes/states/interfaces; function-pointer typedefs for encoding/decoding/relocation hooks; internal descriptor structs for formats, slots, operands, iclasses, opcodes, regfiles, interfaces, functional units, states, sysregs, lookup tables, and the master `xtensa_isa_internal`.
- Dependencies: depends heavily on public opaque types and helper typedefs from `xtensa-isa.h` (`xtensa_insnbuf`, `xtensa_regfile`, `xtensa_funcUnit_use`, etc.).
- Integration role: implementation side of the ISA reflection/encode/decode library; table-driven decoding and lookup live here.
- Risks/study notes: many arrays are raw pointers with parallel counts; consistency bugs would surface as decoder corruption rather than compile-time errors.

## `sources/binutils-gdb/include/xtensa-isa.h`
- Purpose: public API for introspecting, decoding, encoding, and querying configurable Xtensa ISAs.
- Important symbols: opaque handle `xtensa_isa`, entity ID typedefs, error enum `xtensa_isa_status`, instruction-buffer helpers, lifecycle APIs (`xtensa_isa_init/free`), and a broad query surface for formats, opcodes, operands, regfiles, states, sysregs, interfaces, and functional units.
- Integration role: this is the stable front door for assemblers, disassemblers, simulators, and code generators needing target-specific ISA knowledge without hard-coded tables.
- Dependencies: only primitive C/C++ support; concrete behavior is backed by internal tables from `xtensa-isa-internal.h`.
- Risks/study notes: API is intentionally low-level and stateful. Many functions return `XTENSA_UNDEFINED` or status codes rather than hard failures, so callers must check aggressively to avoid silently treating invalid encodings as real instructions.

## `sources/binutils-gdb/ld/MAINTAINERS`
- Purpose: ld defers maintainer metadata to `../binutils/MAINTAINERS`.
- Integration role: administrative pointer only; no build/runtime impact.
- Risks/study notes: effectively a placeholder, but it does keep licensing text local to the `ld` subtree.

## `sources/binutils-gdb/ld/Makefile.am`
- Purpose: Automake source for building GNU `ld`, generating emulation sources, docs, tests, plugins, and install rules.
- Important configuration: toolchain regeneration overrides for `YACC`/`LEX`; zlib/jansson/zstd integration; target-tool compiler discovery (`CC_FOR_TARGET`, `CXX_FOR_TARGET`); emulation selection via `EMUL`, `EMULATION_OFILES`, generated `ldemul-list.h`; `GENSCRIPTS` drives `e*.c` linker-script/emulation source generation.
- Dependencies/integration: ties `ld` to `bfd`, `libiberty`, optional `libctf`, generated parsers (`ldgram`, `ldlex`, `deffilep`), DejaGnu tests, dummy plugins, and installed `ldscripts`. It also bakes config-derived values into `ldmain.o` and `ldfile.o`.
- Build risks: very generation-heavy. Correct builds depend on configure substitutions, generated headers being ready early, and special rules disabling `-Werror` around yacc/flex outputs. Cross/native behavior changes via many shell fragments and install symlink fallbacks.
- Study notes: the large `ALL_EMULATION_SOURCES` and `ALL_64_EMULATION_SOURCES` lists show `ld`’s architecture fanout. The `e%.c` rule plus `genscripts.sh` is the key mechanism for per-target emulation glue generation.
