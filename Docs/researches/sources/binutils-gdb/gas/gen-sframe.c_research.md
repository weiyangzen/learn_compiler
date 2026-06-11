# Research: sources/binutils-gdb/gas/gen-sframe.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/gen-sframe.c`
Purpose: translates generated DWARF CFI/FDE data into GAS-emitted SFrame section contents, including version-3 encoding, per-function frame row synthesis, and size optimizations.

Important symbols/configuration: gated by `#ifdef support_sframe_p`; `SFRAME_FRE_TYPE_SELECTION_OPT` enables deferred optimization of FRE address size via custom `rs_sframe` frags. Core state includes `all_sframe_fdes`, `last_sframe_fde`, `sframe_ver_ops`. Major helpers: row/FDE alloc/free, dataword-size selection, `create_fre_start_addr_exp`, `create_func_info_exp`, output routines, translation context management, many `sframe_xlate_do_*` handlers for DWARF CFA ops, `create_sframe_all`, `output_sframe`.

Dependencies/integration: depends on `as.h`, `subsegs.h`, `sframe.h`, `sframe-internal.h`, `gen-sframe.h`, `dw2gencfi.h`, `leb128.h`, frag APIs, symbol/expression machinery, target hooks/macros such as `sframe_get_abi_arch`, `sframe_ra_tracking_p`, `sframe_support_flex_fde_p`, and optional AArch64 extras.

Risks: translation is intentionally partial; unsupported or ambiguous CFI patterns disable SFrame generation with warnings. Architecture-specific special cases are numerous, especially s390x CFA offset encoding and AArch64 PAUTH/RA handling. The deferred frag encoding relies on symbolic composite expressions tagged with unusual ops (`O_absent`, `O_modulus`) for later fixup logic.

Study notes: this file is split into two phases: first, consume DWARF FDEs into internal `sframe_func_entry`/`sframe_row_entry` lists; second, serialize the final SFrame section with cross-subsection offsets and per-function FRE payloads.
