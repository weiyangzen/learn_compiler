# Research: sources/binutils-gdb/bfd/i386lynx.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/i386lynx.c`
- Purpose: LynxOS i386 a.out backend with custom relocation I/O and optional core hooks.
- Important symbols/configuration: overrides `WRITE_HEADERS` to emit symbols before relocation in Lynx-specific order; defines `swap_std_reloc_out/in`, `swap_ext_reloc_out/in`, `slurp_reloc_table`, `squirt_out_relocs`, and `canonicalize_reloc`; `MOVE_ADDRESS` converts a.out absolute relocation encoding to BFD section-relative form.
- Dependencies: shared a.out machinery (`libaout.h`, `aout/aout64.h`, `aout-target.h`), Lynx relocation bit macros/types, optional `LYNX_CORE` core callbacks.
- Integration role: adapts Lynx’s relocation encoding/decoding to BFD’s internal `arelent` model while preserving the generic a.out target scaffolding.
- Risks: relocation parsing uses hand-decoded bitfields and big-endian constants in the input path; `r_index = bytes->r_index[1]` looks intentionally narrow and is easy to misunderstand without format context. `MOVE_ADDRESS` macro is dense and correctness-critical.
- Study notes: this file is the main example in this set of BFD’s “shared generic core plus local relocation dialect” design.
