# Research: sources/bpf-next/arch/parisc/math-emu/fpbits.h

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fpbits.h`
- Purpose: provides the primitive bitfield extraction/masking/deposit macros on which the entire math-emulation bit layout is built.
- Key symbols/deps: `HOSTWDSZ` defaults to `32`; core macros are `Bitfield_extract`, `Bitfield_signed_extract`, `Bitfield_mask`, and `Bitfield_deposit`; comments document the assumption that bit 0 is the MSB of a 32-bit quantity.
- Integration/risks/study notes: all `S*`, `D*`, status-register, and instruction-field accessors in other headers expand through these macros; arguments may be evaluated multiple times and semantics rely on host/compiler shift behavior matching the documented 32-bit model, so this is foundational but brittle code.
