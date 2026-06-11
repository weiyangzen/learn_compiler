# Research: sources/bpf-next/arch/powerpc/kernel/reloc_64.S

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/reloc_64.S`
Purpose: 64-bit kernel self-relocator for early boot.

Important symbols/configuration: `_GLOBAL(relocate)` finds `.dynamic` relocation metadata, computes the final relocation delta, and applies `R_PPC64_RELATIVE` and `R_PPC64_UADDR64` relocations across `.rela.dyn`.

Dependencies/integration: uses linker-provided section symbols and is called before higher-level boot code assumes final addresses; simpler than the 32-bit version because only two relocation types are handled and no explicit icache flush loop is needed in this code path.

Risks: relocation-type coverage is intentionally limited; any new early relocation need would require assembly updates.

Study notes: compare with `reloc_32.S` for the shared algorithm and narrower ppc64 relocation surface.
