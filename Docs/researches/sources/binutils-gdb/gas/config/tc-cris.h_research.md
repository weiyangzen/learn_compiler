# Research: sources/binutils-gdb/gas/config/tc-cris.h

Source group: `group-000178-9e3acfebfd79`
Grouped report: `Docs/researches/groups/group-000178-9e3acfebfd79_research.md`

## `sources/binutils-gdb/gas/config/tc-cris.h`
Purpose: CRIS target header defining GAS integration macros, output-format selection, relocation policy, relaxation routing, and symbol/output quirks.

Important symbols/configuration:
- Dynamic format/machine selection: `TARGET_FORMAT cris_target_format()`, `TARGET_MACH cris_mach()`, `TARGET_ARCH bfd_arch_cris`.
- Little-endian encoding: `md_number_to_chars number_to_chars_littleendian`.
- Relaxation integration: `TC_GENERIC_RELAX_TABLE md_cris_relax_table`, custom `md_relax_frag` dispatch to `cris_relax_frag` for non-same-segment cases.
- Relocation policy: `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_LOCAL`, `tc_fix_adjustable`, `MD_APPLY_SYM_VALUE 0`.
- Symbol/output shaping: `tc_frob_symbol` suppresses ELF `*ABS*` and unresolved noise, `LOCAL_LABELS_DOLLAR 1`.
- Broken `.word` validation: `TC_CHECK_ADJUSTED_BROKEN_DOT_WORD`.

Dependencies:
- Expects helper functions from `tc-cris.c`: `cris_target_format`, `cris_mach`, `cris_relax_frag`, `md_cris_force_relocation`, `tc_cris_check_adjusted_broken_word`.

Integration role:
- Encodes CRIS-specific answers to generic GAS questions: when to relax, when to force relocations, when section-symbol reduction is forbidden, and how to choose target flavor/machine.
- Protects CRIS PIC relocations from over-resolution.

Risks:
- The comments note some macros are workaround-like rather than principled, especially `MD_APPLY_SYM_VALUE`.
- `tc_fix_adjustable` allows `BFD_RELOC_CRIS_32_GOTREL` adjustment while blocking other PIC relocs; this distinction matters for linker semantics.

Study notes:
- This header is important for understanding why CRIS needs custom relax handling beyond same-segment PC-relative defaults.
- It also documents several object-file cleanliness decisions not obvious from the C implementation alone.
