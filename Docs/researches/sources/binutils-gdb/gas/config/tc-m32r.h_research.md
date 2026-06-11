# Research: sources/binutils-gdb/gas/config/tc-m32r.h

Source group: `group-000186-9f7ff4a9cef5`
Grouped report: `Docs/researches/groups/group-000186-9f7ff4a9cef5_research.md`

## `sources/binutils-gdb/gas/config/tc-m32r.h`
- Header bridge for the M32R backend, defining how GAS calls into `tc-m32r.c`.
- Target identity is dynamic: `TARGET_FORMAT` calls `m32r_target_format()`, and `LISTING_HEADER` depends on `target_big_endian`. Default object endianness is big-endian unless overridden.
- Enables M32R-specific syntax/semantics: `DOUBLEBAR_PARALLEL` for `||`, relax-table wiring, `TC_CGEN_MAX_RELAX 6`, custom alignment fill handling, and start-label logic that forces `m32r_fill_insn(0)` at labels.
- Hooks in backend-specific relocation/fixup behavior: custom adjustability, fixup recording (`md_cgen_record_fixup_exp`), file-finalization reorder pass (`tc_frob_file_before_fix`), force-relocation policy, section-change hook, pending-output flush, and ELF final processing.
- Defines `O_PIC_reloc` as `O_md1` and routes suffix parsing plus CGEN fixup-expression handling through M32R-specific code.
- Risks: many important behaviors are hidden behind macros; the label hook means parsing and alignment are coupled, not independent.
