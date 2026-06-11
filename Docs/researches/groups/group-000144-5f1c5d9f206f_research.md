## `sources/binutils-gdb/bfd/pdp11.c`
Purpose: full BFD back end for PDP-11 `a.out`, especially 2.11BSD-style files. It handles object recognition, header swap in/out, section layout, symbol/string table I/O, relocation I/O, line lookup, linker symbol ingestion, and final link emission.

Important symbols/configuration: target constants (`TARGETNAME`, `DEFAULT_ARCH`, `TARGET_PAGE_SIZE`, `RELOC_SIZE`), PDP-11-specific on-disk headers (`pdp11_external_exec`, `pdp11_external_nlist`), redefined 16-bit `N_*` symbol codes, and `howto_table_pdp11` for 16/16-pcrel/32 relocations. A notable compatibility hack is `is_stab()`, which disambiguates `.stab` vs normal symbols by checking for `:` in names because PDP-11 `N_EXT` collides with some STABS values. The backend target is published via `const bfd_target MY(vec)`.

Dependencies: heavily layered on generic BFD/a.out infrastructure from `libbfd.h`, `libaout.h`, `aout-target.h`, `bfdlink.h`, `aout/aout64.h`, `aout/stab_gnu.h`, and `aout/ar.h`. Many operations defer to shared helpers/macros like `NAME(aout,...)`, `_bfd_final_link_relocate`, `_bfd_stringtab_*`, and generic link hash utilities.

Integration role: this file is not just a format descriptor; it is the PDP-11 a.out implementation. The `some_aout_object_p`, `mkobject`, `set_section_contents`, `slurp_symbol_table`, `slurp_reloc_table`, `link_add_symbols`, `final_link`, and target jump tables make it the binding point between generic BFD/linker code and PDP-11-specific layout/encoding rules.

Risks: several TODO/unfinished paths are explicit: no V7/overlay/old archive support, unsupported overlays in symbol decoding, TODOs in reloc link-order emission and reloc-address rewriting, and an `internal error` fallback in `swap_exec_header_out`. Relocation handling is highly format-specific and brittle; malformed inputs can fall back to degraded behavior rather than hard failure. The backend also relies on legacy/nonportable conventions such as PDP-endian 32-bit helpers (`bfd_getp32`/`bfd_putp32`) and heuristic executable detection.

Study notes: focus first on `swap_exec_header_in/out`, `adjust_*_magic`, `translate_*_sym_flags`, `pdp11_aout_swap_reloc_in/out`, and `NAME(aout, final_link)`. Those functions explain the ABI layout, symbol model, relocation encoding, and how generic BFD link state is mapped back into PDP-11 a.out output.

## `sources/binutils-gdb/bfd/pe-aarch64.c`
Purpose: thin target-definition wrapper that instantiates the generic AArch64 COFF/PE backend for PE32+ little-endian images and bigobj objects.

Important symbols/configuration: target identities (`aarch64_pe_le_vec`, `aarch64_pe_bigobj_le_vec`), names (`pe-aarch64-little`, `pe-bigobj-aarch64-little`), architecture/page size/endian macros, `COFF_WITH_peAArch64`, `COFF_WITH_PE`, `COFF_WITH_PE_BIGOBJ`, and `AOUTSZ`/`PEAOUTHDR` override to force 64-bit PE optional-header layout. `COFF_SECTION_ALIGNMENT_ENTRIES` encodes default section alignment exponents for common PE sections.

Dependencies: pulls in COFF/PE machinery from `coff/aarch64.h`, `coff/internal.h`, `coff/pe.h`, `libcoff.h`, `libpei.h`, then includes `coff-aarch64.c` as the template implementation.

Integration role: compile-time specialization file. It supplies preprocessor parameters so the shared `coff-aarch64.c` code emits the correct BFD target vectors and PE behavior for AArch64.

Risks: almost all behavior is hidden in `coff-aarch64.c`; mistakes here are mostly configuration mistakes. The file duplicates `#include "sysdep.h"` / `#include "bfd.h"` twice, which is harmless but signals wrapper-style assembly rather than standalone logic.

Study notes: read this together with `coff-aarch64.c`; the interesting content here is the macro surface, especially section alignment policy and the forced PE32+ header sizing.

## `sources/binutils-gdb/bfd/pe-arm-wince.c`
Purpose: WinCE-specific wrapper around the generic ARM PE backend.

Important symbols/configuration: overrides target names/vectors (`arm_pe_wince_*`), removes leading underscores (`TARGET_UNDERSCORE 0`, `USER_LABEL_PREFIX ""`), sets local label prefix `.`, replaces `bfd_pe_print_pdata` with `_bfd_pe_print_ce_compressed_pdata`, and redirects ARM interworking hooks to WinCE-specific implementations (`bfd_arm_wince_pe_*`).

Dependencies: depends on `pe-arm.c`, which in turn specializes `coff-arm.c`. The WinCE-specific pdata printer and interworking helpers must exist elsewhere in the BFD PE/ARM codebase.

Integration role: selects WinCE ABI quirks without duplicating the main ARM PE implementation. This is effectively a configuration veneer.

Risks: behavior is opaque unless the downstream WinCE hook implementations are inspected. Symbol decoration differences and compressed pdata handling are ABI-visible, so wrong hook wiring here would affect unwind/debug/runtime compatibility.

Study notes: compare against `pe-arm.c` to isolate exactly what WinCE changes: naming, pdata decoding, and interworking/allocation flow.

## `sources/binutils-gdb/bfd/pe-arm.c`
Purpose: generic ARM PECOFF backend wrapper used to instantiate normal ARM PE targets, or to serve as a base for variants like WinCE.

Important symbols/configuration: default targets (`arm_pe_le_vec`, `arm_pe_be_vec`), `COFF_WITH_PE`, `PCRELOFFSET true`, `COFF_LONG_SECTION_NAMES`, section-alignment table for standard PE sections plus `.zdebug`, and default ARM interworking hook aliases (`bfd_armpe_*`) unless overridden by a wrapper.

Dependencies: includes `coff-arm.c`, so most real logic lives there. Depends on shared PE/COFF macro contracts expected by the generic ARM COFF source.

Integration role: macro-driven target instantiation. It sets PE/ARM policy knobs and then reuses the shared ARM COFF implementation.

Risks: the alignment table is part of output ABI/layout policy; wrong values affect section alignment in produced files. Interworking hook selection is compile-time, so variant wrappers must override before inclusion or they silently inherit defaults.

Study notes: treat this as the configuration layer for `coff-arm.c`. The most useful comparison is with `pe-arm-wince.c`, which shows which knobs are expected to vary per ARM PE subtarget.

## `sources/binutils-gdb/bfd/pe-i386.c`
Purpose: PECOFF backend wrapper for 32-bit x86, including bigobj support.

Important symbols/configuration: targets (`i386_pe_vec`, `i386_pe_big_vec`), names (`pe-i386`, `pe-bigobj-i386`), PE/bigobj enablement macros, `TARGET_UNDERSCORE '_'`, `COFF_SUPPORT_GNU_LINKONCE`, `COFF_LONG_FILENAMES`, and section-alignment rules for import/debug/pdata/linkonce-debug sections.

Dependencies: delegates implementation to `coff-i386.c`; depends on generic PE/COFF support implied by those templates.

Integration role: binds generic i386 COFF logic to Windows PE conventions, symbol decoration, and bigobj object support.

Risks: symbol underscore policy is externally visible and toolchain-sensitive. Bigobj enablement affects large section/symbol-count handling but no local logic validates it here; correctness depends entirely on `coff-i386.c`.

Study notes: this file is mostly a manifest of x86 PE policy. Compare with `pe-x86_64.c` to see which features are shared and which differ by word size and ABI.

## `sources/binutils-gdb/bfd/pe-mcore.c`
Purpose: PECOFF backend wrapper for Motorola MCore.

Important symbols/configuration: default target names/vectors, `COFF_WITH_PE`, `PCRELOFFSET true`, `COFF_LONG_SECTION_NAMES`, `MCORE_PE`, and optional `bfd_pe_print_pdata` defaulting to `NULL`.

Dependencies: includes `coff-mcore.c`; relies on that file and shared PE support for all real backend behavior.

Integration role: supplies the preprocessor contract that tells the generic MCore COFF backend it is building a PE flavor, with optional pdata printing.

Risks: very little local logic exists; the main risk is that pdata support is optional and may be absent (`NULL`), so tools depending on pdata pretty-printing or unwind introspection may have target-specific gaps.

Study notes: `MCORE_PE` is the notable knob here; inspect `coff-mcore.c` for branches keyed off it.

## `sources/binutils-gdb/bfd/pe-sh.c`
Purpose: minimal PECOFF target wrapper for SuperH little-endian PE.

Important symbols/configuration: target symbol/name (`sh_pe_le_vec`, `pe-shl`), `COFF_WITH_PE`, `PCRELOFFSET true`, `TARGET_UNDERSCORE '_'`, and `COFF_LONG_SECTION_NAMES`.

Dependencies: all substantive implementation is inherited from `coff-sh.c`.

Integration role: defines the SH PE target vector and PE-specific compile-time behavior with almost no local specialization.

Risks: because the wrapper is so thin, any SH/PE quirks must be hidden in `coff-sh.c`; nothing in this file documents section alignment policy or pdata/unwind handling, so target behavior is less explicit than in other PE wrappers.

Study notes: this is one of the clearest examples of the BFD pattern “set macros, include generic backend source.” Read only as the entry point for `coff-sh.c`.

## `sources/binutils-gdb/bfd/pe-x86_64.c`
Purpose: PECOFF backend wrapper for x86-64, with one local linker customization for PE-to-ELF PDE linking.

Important symbols/configuration: target names/vectors (`x86_64_pe_vec`, `x86_64_pe_big_vec`), PE/PE+bigobj macros, optional underscore policy via `USE_MINGW64_LEADING_UNDERSCORES`, GNU linkonce and long filename support, and alignment rules that use larger exponents for `.bss/.data/.rdata/.text` than 32-bit x86. It also redirects pdata printing to `pex64_bfd_print_pdata`.

Dependencies: includes low-level COFF/PE headers plus `coff-x86_64.c`. The external `pex64_bfd_print_pdata` is implemented in another source file (`pei-x86_64.c` per comment).

Integration role: mostly a wrapper, but it adds `pex64_link_add_symbols()`, which intercepts `_bfd_coff_link_add_symbols` to create an indirect `__ImageBase -> __executable_start` alias when linking Windows x86-64 relocatable objects into an ELF PDE output. That is a cross-format bridge for `R_AMD64_IMAGEBASE`.

Risks: the `__ImageBase` special case is narrow but ABI-critical; if the output flavor or PDE condition is misdetected, image-base-relative relocations can fail in PE-to-ELF flows. As with other wrappers, most behavior is hidden in `coff-x86_64.c`, so local review should not over-assume completeness.

Study notes: this is the only PE wrapper in the set with meaningful local code. Study `pex64_link_add_symbols()` first, then compare its macro surface with `pe-i386.c` to understand 64-bit PE-specific differences.
