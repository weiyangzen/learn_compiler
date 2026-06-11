# Research: sources/bpf-next/sound/ppc/burgundy.h

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/burgundy.h`
- Purpose: address map, defaults, output-enable bits, headphone-detect masks, and volume offset constants for Burgundy hardware.
- Important symbols: `MASK_ADDR_BURGUNDY_*` register addresses, `DEF_BURGUNDY_*` initialization values, `BURGUNDY_OUTPUT_*` output-enable bits, and `BURGUNDY_VOLUME_OFFSET`.
- Dependencies: used directly by `burgundy.c`.
- Integration role: keeps the hard-coded Burgundy register programming table and machine-dependent defaults out of the implementation file.
- Risks: one alias appears odd: `MASK_ADDR_BURGUNDY_GAINMODEM` maps to `MASK_ADDR_BURGUNDY_VOLCH4`, not `GAINCH4`; if intentional it is hardware-specific, if not it is subtle.
- Study notes: volume semantics are offset-based rather than plain linear 0..N, which is why read/write helpers add/subtract `BURGUNDY_VOLUME_OFFSET`.
