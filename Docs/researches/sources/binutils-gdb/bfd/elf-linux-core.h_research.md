# Research: sources/binutils-gdb/bfd/elf-linux-core.h

Source group: `group-000098-86be8b938d22`
Grouped report: `Docs/researches/groups/group-000098-86be8b938d22_research.md`

## `sources/binutils-gdb/bfd/elf-linux-core.h`

Purpose: Linux ELF core-note ABI definitions for `PRPSINFO`, plus inline host-to-target endian serialization helpers for several 32-bit/64-bit and uid/gid-width variants.

Important symbols/configuration:
- External ABI structs:
  - `elf_external_linux_prpsinfo32_ugid32`
  - `elf_external_linux_prpsinfo32_ugid16`
  - `elf_external_linux_prpsinfo64_ugid32`
  - `elf_external_linux_prpsinfo64_ugid16`
- Inline serializers:
  - `swap_linux_prpsinfo32_ugid32_out`
  - `swap_linux_prpsinfo32_ugid16_out`
  - `swap_linux_prpsinfo64_ugid32_out`
  - `swap_linux_prpsinfo64_ugid16_out`
- All structs use `char[]` fields to preserve ABI layout independent of host C type sizes.

Dependencies/integration:
- Depends on `struct elf_internal_linux_prpsinfo` and BFD endian helpers like `bfd_put_8/16/32/64`.
- Intended for writing ELF corefile note-section payloads; the helpers translate internal host-endian representation into target-endian external note layout.

Risks:
- `strncpy` copies fixed-width `pr_fname` and `pr_psargs` without explicit terminator enforcement; this matches fixed-field ABI practice but requires callers to understand truncation/nontermination.
- ABI correctness depends on choosing the right struct variant for target uid/gid width and ELF class.
- The explicit `gap[4]` in 64-bit variants is layout-sensitive; any mismatch with target ABI would corrupt note interpretation.

Study notes:
- This is pure serialization/layout code. The main value is in documenting Linux core ABI differences across old/new ports.
- The use of `ATTRIBUTE_NONSTRING` signals that these fixed buffers are not necessarily NUL-terminated strings.
