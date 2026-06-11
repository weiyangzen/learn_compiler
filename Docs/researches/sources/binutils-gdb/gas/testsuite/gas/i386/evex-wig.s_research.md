# Research: sources/binutils-gdb/gas/testsuite/gas/i386/evex-wig.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-wig.s`
- Purpose: positive coverage for EVEX `WIG` instructions and related EVEX-only scalar move/conversion/extend forms.
- Important symbols/config: explicit `{evex}` on legacy-looking forms, unprefixed unsigned conversion instructions (`vcvt*usi`, `vcvtusi2*`), masked `vmovss/vmovsd/vmovsh`, sign/zero-extending `vpmovsx*`/`vpmovzx*`, and a late `.intel_syntax noprefix` switch.
- Dependencies/integration: stresses GAS opcode table distinctions between WIG/W0/W1, EVEX-forced encodings, mask parsing, compressed displacement boundaries, and AVX-512 register-size legality.
- Risks/study notes: mixed semantic families in one file make it dense; useful for studying where EVEX is mandatory, optional, or forced for older mnemonics.
