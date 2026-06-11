# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2t-defs.h

Source group: `group-000778-458c3acf7101`
Grouped report: `Docs/researches/groups/group-000778-458c3acf7101_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2t-defs.h`
- Purpose: L2 tag-array error register definition header, with model-specific register layout variants.
- Important symbols: `CVMX_L2T_ERR` and `union cvmx_l2t_err`, which contains generic `s` plus per-model overlays (`cn30xx`, `cn31xx`, `cn38xx`, `cn50xx`, `cn52xx`).
- Dependencies: includes `uapi/asm/bitfield.h`; requires `CVMX_ADD_IO_SEG`.
- Integration role: gives low-level software a typed way to decode tag ECC errors, lock errors, failing set/address, and interrupt-enable bits across several OCTEON families.
- Risks: model overlay selection is entirely on the caller; using the wrong struct variant would silently misdecode fields. This is an ABI-sensitive union where family detection must happen outside the file.
- Study notes: the multiple overlays show that even “same register name” is not stable across chip families, which is a recurring pattern in these OCTEON headers.
