# Research: sources/binutils-gdb/gold/reloc.h

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/reloc.h`

Purpose: declarations for relocation tasks, relocatable-reloc strategy tracking, generic relocation helper functions, bit/overflow utilities, and relocation-stream cursoring.

Important symbols/configuration:
- Task classes: `Read_relocs`, `Gc_process_relocs`, `Scan_relocs`, `Relocate_task`.
- `Relocatable_relocs`:
  - Tracks one strategy byte per input reloc.
  - `Reloc_strategy` enum covers copy, section-addend adjustment variants, discard, and target-specific handling.
  - Stores output relocation count and associated `Output_data`.
- `Relocate_functions<size,big_endian>`:
  - Generic relocation primitives for `REL`/`RELA`, absolute/PC-relative, aligned/unaligned, raw-value or `Symbol_value` forms.
  - Overflow modes: `CHECK_NONE`, `CHECK_SIGNED`, `CHECK_UNSIGNED`, `CHECK_SIGNED_OR_UNSIGNED`.
  - Returns `RELOC_OK` or `RELOC_OVERFLOW` where applicable.
- `Limits<bits>` and `Bits<bits>`:
  - sign extension, signed/unsigned overflow checks, signed-or-unsigned fit checks, bit selection.
- `Track_relocs<size,big_endian>`:
  - lightweight sequential reloc scanner with `initialize`, `next_offset`, `next_symndx`, `next_addend`, `advance`, `checkpoint`, `reset`.

Dependencies:
- `elfcpp.h`, `workqueue.h`, optional `<byteswap.h>`.
- Forward declarations for symbol/layout/output/object types.

Integration role:
- Provides the generic relocation vocabulary used by target backends and by the concrete implementations in `reloc.cc`.
- `Relocatable_relocs` is the bridge between scan-time policy decisions and relocation-time rewriting for relocatable output / `--emit-relocs`.

Risks:
- `Relocate_functions` heavily relies on reinterpret casts and target-endian swap helpers; alignment assumptions matter for aligned variants.
- Several APIs encode subtle semantic differences between REL and RELA, or between raw-value and `Symbol_value` relocations; misuse is easy.
- `Relocatable_relocs` strategy vector must stay index-synchronized with input relocation order.

Study notes:
- This header is the best map of gold’s generic relocation abstractions before reading any target backend.
- The overload families in `Relocate_functions` are systematic: absolute vs PC-relative, section-addend vs relocation-addend, aligned vs unaligned.
