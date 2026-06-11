# Research: sources/binutils-gdb/bfd/ns32k.h

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/ns32k.h`
Purpose: Declaration header for ns32k relocation/immediate/displacement helpers used across ns32k backends.

Important symbols/configuration:
- Relocation helpers: `_bfd_ns32k_relocate_contents`, `_bfd_do_ns32k_reloc_contents`, `_bfd_ns32k_final_link_relocate`.
- Operand extract/store helpers: `_bfd_ns32k_get_displacement`, `_bfd_ns32k_get_immediate`, `_bfd_ns32k_put_displacement`, `_bfd_ns32k_put_immediate`.
- BFD reloc callbacks: `_bfd_ns32k_reloc_disp`, `_bfd_ns32k_reloc_imm`.

Dependencies:
- Depends on BFD core types like `reloc_howto_type`, `arelent`, `asymbol`, `asection`.

Integration role:
- Supplies the ABI surface for ns32k relocation logic, likely consumed by multiple ns32k object-format backends.
- Keeps arch-specific relocation machinery separate from target wrappers such as NetBSD or Mach a.out variants.

Risks:
- No inline documentation here; semantics of displacement/immediate width arguments must be learned from implementations.
- Because this is only declarations, mismatch risk is in callers assuming encoding details incorrectly.

Study notes:
- Useful as an index of ns32k relocation entry points.
- The split between generic “contents” relocation and final-link relocation suggests reuse across partial and final link phases.
