# Research: sources/binutils-gdb/gdb/regformats/regdat.sh

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/regformats/regdat.sh`
- Purpose: shell generator that converts textual register protocol description files into C source initializing `target_desc` register layouts.
- Key flow:
  - `do_read` parses input lines split on `:` while preserving empty fields around `::`.
  - Recognized directives: `name`, `xmltarget`, `xmlarch`, `xmlosabi`, `expedite`, `feature`, `osabi`; anything else is treated as a register-size/type entry.
  - Emits `init_registers_${name}` that builds a `target_desc`, creates registers with `tdesc_create_reg`, sets XML target metadata, expedited register list, and OSABI.
- Important outputs/configuration:
  - Writes to `new-$3` then atomically `mv`s to `$3`.
  - Greps `$2` to derive `GDB_OSABI_*` enum constant from an OSABI table.
  - The generated code includes `regdef.h` and `tdesc.h`.
- Dependencies:
  - Requires POSIX shell, `sed`, `expr`, `grep`, `mv`, readable input definition file, and an OSABI mapping file.
  - Output assumes GDB target-description runtime helpers exist.
- Integration role: build-time codegen for remote protocol / target-description register metadata.
- Risks:
  - Shell parsing is brittle; whitespace, comments, and malformed `:` usage can break generation.
  - Generated copyright banner is stale (`2001-2013`) relative to surrounding sources.
  - `osabi_enum` extraction depends on the exact formatting of `$2`.
- Study notes: useful when tracing where architecture-specific `init_registers_*` sources come from; not runtime logic.
