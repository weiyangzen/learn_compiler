# Research: sources/bpf-next/arch/parisc/kernel/alternative.c

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/alternative.c`
Purpose: runtime application of PA-RISC alternative instruction patches.

Important symbols/configuration:
- Boot param `no-alternatives` disables non-`ALT_COND_ALWAYS` replacements.
- `apply_alternatives()` computes `cond_check` from CPU count, cache presence, QEMU, split-TLB, and I/O-PDIR FDC capability.
- Special handling:
  - `INSN_PxTLB` may become `pdtlb,l` by setting bit 10 on PA2.0+.
  - Multi-instruction NOP replacement becomes a branch-over-NOP block for long spans.
  - Negative `len` means copy a replacement instruction block from a relative source.
- `apply_alternatives_all()` temporarily makes kernel text writable, applies boot-time patches, and disables static keys for absent caches.

Dependencies/integration:
- Depends on `struct alt_instr`, cache info, CPU feature globals, static keys, kernel text write toggling.

Risks/study notes:
- Writes directly into kernel text; safety depends on text RW window and post-patch coherency handled elsewhere.
- Relative address arithmetic on `orig_offset` / `replacement` is fragile and tightly format-dependent.
