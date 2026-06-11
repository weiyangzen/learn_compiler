# Research: sources/binutils-gdb/binutils/objdump.h

Source group: `group-000160-0d57c11fff8e`
Grouped report: `Docs/researches/groups/group-000160-0d57c11fff8e_research.md`

## `sources/binutils-gdb/binutils/objdump.h`

Purpose: small interface for objdump target-private dump extensions. It lets generic `objdump.c` discover per-format `-P/--private` options and invoke matching dump handlers.

Important symbols/configuration:
- `extern int wide_output;` exposes shared formatting state to target-private dump files.
- `struct objdump_private_option` models a named private sub-option with a mutable `selected` flag set by `objdump.c`.
- `struct objdump_private_desc` is the plugin descriptor: `help`, `filter`, `dump`, and `options`.
- Declares known target descriptors: `objdump_private_desc_elf32_avr`, `objdump_private_desc_xcoff`, `objdump_private_desc_pe`, `objdump_private_desc_mach_o`.

Dependencies:
- Relies on `FILE` and `bfd *`; consumers are expected to include BFD and stdio-related headers before or with this header.
- Coupled directly to `objdump.c`’s `objdump_private_vectors[]` and option-decoding logic.

Integration role:
- Defines the ABI between generic objdump core and format-specific private dump implementations.
- Enables new target-specific private dumps without changing the core dispatch model beyond vector registration.

Risks:
- `selected` flags are mutable shared state on static option arrays, so handlers are not reentrant/thread-safe.
- Interface is minimal; target code must self-manage validation and output conventions.

Study notes:
- This header is best understood alongside `dump_target_specific()` in `objdump.c`.
- The pattern is descriptor-based, not callback registration at runtime; extensions are compile-time linked.
