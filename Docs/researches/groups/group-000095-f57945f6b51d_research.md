## `sources/binutils-gdb/bfd/cpu-s390.c`
- Purpose: registers BFD arch descriptors for S/390 31-bit and 64-bit targets; `bfd_s390_arch` is the exported root.
- Important symbols/deps: macro `N(...)` fills `bfd_arch_info_type`; uses `bfd_arch_s390`, `bfd_mach_s390_31`, `bfd_mach_s390_64`, and default BFD callbacks from `libbfd.h`.
- Integration/risk/study: `BFD_DEFAULT_TARGET_SIZE` decides which variant is default and which is chained via `next`; changing defaults affects canonical target naming and matching.

## `sources/binutils-gdb/bfd/cpu-score.c`
- Purpose: defines Score architecture descriptors with `score7` as default and `score3` as alternate.
- Important symbols/deps: custom `compatible()` only accepts exact `arch` and `mach` matches; exports `bfd_score_arch` plus `arch_info_struct[0]`.
- Integration/risk/study: compatibility is stricter than many other CPU files, so mixed Score machine variants will never coalesce through BFD compatibility checks.

## `sources/binutils-gdb/bfd/cpu-sh.c`
- Purpose: declares a long chain of SuperH machine variants and bridges BFD machine IDs to opcode-layer SH feature masks.
- Important symbols/deps: exports `bfd_sh_arch`; `bfd_to_arch_table` maps `bfd_mach_sh*` values to `arch_*`/`arch_*_up` flags from `../opcodes/sh-opc.h`; helper APIs are `sh_get_arch_from_bfd_mach`, `sh_get_arch_up_from_bfd_mach`, and `sh_get_bfd_mach_from_arch_set`.
- Integration/risk/study: this file is the coupling point between BFD target selection and opcode/disassembler feature gating; adding a new SH variant requires updating both the arch chain and `bfd_to_arch_table`, or conversions return `SH_ARCH_UNKNOWN_ARCH` / hit `BFD_ASSERT`.

## `sources/binutils-gdb/bfd/cpu-sparc.c`
- Purpose: registers SPARC machine variants from classic 32-bit parts through many v8+/v9 extensions.
- Important symbols/deps: `arch_info_struct[]` is a linked list of `bfd_arch_info_type` nodes; `bfd_sparc_arch` is the default root; uses default compatibility and scan hooks.
- Integration/risk/study: variant ordering is the discovery order BFD clients will traverse; adding new SPARC sub-architectures means preserving sensible 32/64-bit naming and default behavior.

## `sources/binutils-gdb/bfd/cpu-spu.c`
- Purpose: defines the SPU target as a single exported architecture descriptor with printable name `spu:256K`.
- Important symbols/deps: `spu_compatible()` only permits compatibility when `b->arch == bfd_arch_spu`, then defers to `bfd_default_compatible`.
- Integration/risk/study: intentionally isolates SPU from other architectures; there is only one machine node, so any future subtype work would need new chaining and compatibility rules.

## `sources/binutils-gdb/bfd/cpu-tic30.c`
- Purpose: single-node BFD descriptor for TI TMS320C30.
- Important symbols/deps: exports `bfd_tic30_arch`; fixed 32-bit word/address, 8-bit byte, section alignment power 2, default BFD hooks.
- Integration/risk/study: no variant logic exists here; any ABI or machine split would require introducing machine numbers and a compatibility policy.

## `sources/binutils-gdb/bfd/cpu-tic4x.c`
- Purpose: defines TMS320C3x/C4x descriptors and a custom string scanner for permissive target-name parsing.
- Important symbols/deps: `tic4x_scan()` accepts prefixes like `ti`, `tms320`, optional `C/c`, then series digit `3` or `4`; exports `bfd_tic3x_arch` and `bfd_tic4x_arch`.
- Integration/risk/study: the file models DSP-style `32` bits per byte, which is easy to miss; the scan logic is intentionally loose and may accept odd spellings, so parser changes affect CLI target selection.

## `sources/binutils-gdb/bfd/cpu-tic54x.c`
- Purpose: single-node descriptor for TI TMS320C54x.
- Important symbols/deps: exports `bfd_tic54x_arch`; uses 16-bit word, 16-bit address, and unusually 16-bit byte metadata.
- Integration/risk/study: comments already note address-size caveats for the `548`; consumers relying on generic byte assumptions need extra care.

## `sources/binutils-gdb/bfd/cpu-tic6x.c`
- Purpose: single exported BFD descriptor for TI C6X.
- Important symbols/deps: `bfd_tic6x_arch` uses no machine-number subtyping and all default BFD callbacks.
- Integration/risk/study: intentionally minimal; any future sub-ISA distinction must be layered elsewhere or added here explicitly.

## `sources/binutils-gdb/bfd/cpu-tilegx.c`
- Purpose: registers 64-bit TILE-Gx as default and 32-bit TILE-Gx as alternate.
- Important symbols/deps: macro `N(...)` fills `bfd_arch_info_type`; exports `bfd_tilegx_arch` and `bfd_tilegx32_arch`.
- Integration/risk/study: the `next` chain is the only place the 32-bit variant is surfaced here, so machine discovery depends on preserving that link.

## `sources/binutils-gdb/bfd/cpu-tilepro.c`
- Purpose: single-node descriptor for TILEPro.
- Important symbols/deps: `bfd_tilepro_arch` uses `bfd_arch_tilepro`/`bfd_mach_tilepro`, 32-bit word/address, default hooks.
- Integration/risk/study: no variant logic; this is purely target registration glue.

## `sources/binutils-gdb/bfd/cpu-v850.c`
- Purpose: declares V850-family machine variants for the “old gcc ABI”, encoded directly in printable names like `v850e:old-gcc-abi`.
- Important symbols/deps: macro `N(...)` appends `:old-gcc-abi`; exports `bfd_v850_arch` and a variant chain in `arch_info_struct`.
- Integration/risk/study: variant naming is ABI-significant, not just cosmetic; the `v850e2v4` entry reuses `bfd_mach_v850e3v5` in this snippet, which is worth verifying before edits because it is either an aliasing choice or a suspicious constant reuse.

## `sources/binutils-gdb/bfd/cpu-v850_rh850.c`
- Purpose: parallel V850-family registration for the RH850 ABI.
- Important symbols/deps: macro `R(...)` builds `bfd_arch_v850_rh850` descriptors; exports `bfd_v850_rh850_arch` and a compatibility alias node `"v850-rh850"` for legacy spelling.
- Integration/risk/study: this file separates ABI families at the BFD architecture level even though the architecture name string stays `"v850"`; as above, reused machine constants deserve careful review when extending the table.

## `sources/binutils-gdb/bfd/cpu-vax.c`
- Purpose: single exported descriptor for VAX.
- Important symbols/deps: `bfd_vax_arch` is the one and only machine; standard compatibility and scan hooks.
- Integration/risk/study: purely declarative target registration.

## `sources/binutils-gdb/bfd/cpu-visium.c`
- Purpose: single-node registration for Visium.
- Important symbols/deps: `bfd_visium_arch` uses `bfd_arch_visium`/`bfd_mach_visium`, alignment power 2, default BFD helpers.
- Integration/risk/study: simple descriptor file; changes mostly affect target-name resolution and default metadata.

## `sources/binutils-gdb/bfd/cpu-wasm32.c`
- Purpose: registers the WebAssembly 32-bit target.
- Important symbols/deps: macro `N(...)` creates `bfd_arch_wasm32` descriptors; exports `bfd_wasm32_arch` and also defines `arch_info_struct[]` containing what appears to be the same machine again.
- Integration/risk/study: the exported root points at another identical default node, which is unusual compared with other CPU files; this is a good study point before refactoring target enumeration.

## `sources/binutils-gdb/bfd/cpu-xgate.c`
- Purpose: single-node descriptor for Freescale XGATE.
- Important symbols/deps: `bfd_xgate_arch` models 16-bit words but 32 bits of address state (“16 bit address and PPAGE value”).
- Integration/risk/study: address metadata is nontrivial; consumers must not assume word size and address size match.

## `sources/binutils-gdb/bfd/cpu-xstormy16.c`
- Purpose: single exported descriptor for XSTORMY16.
- Important symbols/deps: `bfd_xstormy16_arch` uses 16-bit words, 32-bit addresses, and default hooks.
- Integration/risk/study: minimal registration file with mixed-size metadata.

## `sources/binutils-gdb/bfd/cpu-xtensa.c`
- Purpose: single-node registration for Xtensa.
- Important symbols/deps: `bfd_xtensa_arch` sets 32-bit word/address, section alignment power 4, default comparison/scan/fill behavior.
- Integration/risk/study: no subtype handling is visible here; Xtensa configuration complexity must live elsewhere.

## `sources/binutils-gdb/bfd/cpu-z80.c`
- Purpose: declares multiple Z80-family machines and a custom compatibility lattice across Z80/Z180/eZ80/R800/Z80N variants.
- Important symbols/deps: `compatible()` implements asymmetric promotion rules; `arch_info_struct[]` lists variants including 24-bit-address `ez80-adl`; exports `bfd_z80_arch`.
- Integration/risk/study: compatibility semantics are richer than exact-machine matching and encode family relationships directly in BFD; `gbz80` is intentionally isolated, so new variants must be placed carefully to avoid accidental cross-compatibility.

## `sources/binutils-gdb/bfd/cpu-z8k.c`
- Purpose: defines Z8001 and Z8002 as separate Z8K machine descriptors.
- Important symbols/deps: custom `compatible()` requires same `arch` and same `mach`; `bfd_z8k_arch` is default `z8001` and chains to `z8002`.
- Integration/risk/study: unlike Z80, no family promotion exists here; mixed segmented/non-segmented variants remain incompatible by construction.

## `sources/binutils-gdb/bfd/dep-in.sed`
- Purpose: post-processes generated dependency output into BFD’s preferred makefile form.
- Important symbols/config: joins backslash-continued lines, rewrites source/include paths to `$(INCDIR)`/`$(srcdir)`, strips headers like `sysdep.h`, `libbfd.h`, `config.h`, host headers, and emits continued lines prefixed by `A`/`B`.
- Integration/risk/study: tightly coupled to BFD’s directory layout and generated dependency format; path renames or new required headers can be silently dropped by these substitutions.

## `sources/binutils-gdb/bfd/development.sh`
- Purpose: shell-side configuration flags for development-mode behavior.
- Important symbols/config: `development=true`; `experimental=true` with comment “Indicate whether this is a release branch.”
- Integration/risk/study: the variable names/comments imply non-obvious semantics, so scripts sourcing this file likely interpret “experimental” inversely to the human comment.

## `sources/binutils-gdb/bfd/dwarf1.c`
- Purpose: legacy DWARF 1 line lookup for ELF BFD, centered on `_bfd_dwarf1_find_nearest_line` and stash lifetime in `elf_tdata(abfd)->dwarf1_find_line_info`.
- Important symbols/deps: core structs are `dwarf1_debug`, `dwarf1_unit`, `dwarf1_func`, `die_info`, `linenumber`; key helpers are `parse_die`, `parse_line_table`, `parse_functions_in_unit`, `dwarf1_unit_find_nearest_line`, and `_bfd_dwarf1_cleanup_debug_info`.
- Integration role: lazily loads relocated `.debug` and `.line` sections, caches parsed compile units/functions, and answers nearest-line queries for consumers using old DWARF data.
- Risks/study: bounds handling deserves scrutiny; `dwarf1_unit_find_nearest_line` compares against `linenumber_table[i+1]` while iterating `i < line_count`, which makes the last-entry case fragile, and `parse_die` block-form length checks are easy to misread when auditing overflow safety.

## `sources/binutils-gdb/bfd/dwarf2.c`
- Purpose: the main DWARF2-5 implementation for BFD line/function/variable lookup, separate debug file handling, `.gnu_debugaltlink`, range/rnglists parsing, symbol bias discovery, and ELF fallback function lookup.
- Important symbols/deps: primary state lives in `dwarf2_debug` with primary/alt `dwarf2_debug_file`; major decoded objects are `comp_unit`, `abbrev_info`, `line_info_table`, `funcinfo`, `varinfo`; indexing uses a hybrid address trie plus a CU splay tree; dependencies include BFD/ELF APIs, `dwarf2.h`, `demangle.h`, `hashtab.h`, and `splay-tree.h`.
- Integration role: `_bfd_dwarf2_slurp_debug_info` loads and relocates debug sections, `stash_comp_unit`/`parse_comp_unit` lazily decode CUs, `decode_line_info` builds searchable line tables, and `_bfd_dwarf2_find_nearest_line(_with_alt)` / `_bfd_dwarf2_find_inliner_info` expose the lookup interface used by higher-level symbolization code.
- Performance/config: repeated symbol lookups can switch on name-based caches after `STASH_INFO_HASH_TRIGGER`; relocatable objects get synthetic non-overlapping section VMAs via `place_sections` so address-based lookup remains meaningful before final link addresses exist.
- Risks/study: this file is dense with ownership, boundary, and format-version branching; hotspots worth re-reading are form decoding in `read_attribute_value`, range ingestion (`read_ranges`/`read_rnglists`), binary-search lookup code that uses `mid + 1`, and lazy-cache invalidation around section VMAs.
- Notable visible oddities: the compressed-name table contains unusual mappings such as `.debug_srcinfo` -> `.zebug_srcinfo`, and the multi-op `DW_LNS_advance_pc` branch assigns `address` rather than incrementing it, both of which are good audit points before behavior changes.

## `sources/binutils-gdb/bfd/ecoff-bfd.h`
- Purpose: public ECOFF/BFD interface declarations for GP setup and ECOFF debug accumulation/writing.
- Important symbols/deps: exports `_bfd_ecoff_scom_section` plus APIs like `bfd_ecoff_set_gp_value`, `bfd_ecoff_set_regmasks`, `bfd_ecoff_debug_init/free/accumulate`, `bfd_ecoff_debug_externals`, `bfd_ecoff_debug_size`, and debug writers.
- Integration/risk/study: this is ABI-facing glue between BFD back ends and ECOFF debug/link flows; signature changes here ripple across all ECOFF users, especially the accumulate/write pipeline driven by `ecoff_debug_info`, `ecoff_debug_swap`, and `bfd_link_info`.
