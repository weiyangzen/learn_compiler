# Research: sources/bpf-next/arch/mips/lib/csum_partial.S

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/csum_partial.S`
Purpose: optimized assembly for Internet checksum and checksum+copy routines, including EVA-aware user access.

Important symbols/configuration: `csum_partial`; macro-heavy alignment and chunking logic (`CSUM_BIGCHUNK*`, `ADDC*`); shared checksum/copy generator `__BUILD_CSUM_PARTIAL_COPY_USER`; exported symbols include `__csum_partial_copy_nocheck` and EVA/non-EVA user-copy variants.

Dependencies/integration: depends on MIPS ABI width (`USE_DOUBLE`), endianness, EVA support, exception-table fixups, and uaccess conventions.

Risks: highly architecture-specific and exception-sensitive; correctness depends on subtle alignment/odd-buffer handling and exception recovery. EVA and legacy paths differ materially.

Study notes: treat as two subsystems: pure checksum path first, then copy+checksum path with exception-table macros.
