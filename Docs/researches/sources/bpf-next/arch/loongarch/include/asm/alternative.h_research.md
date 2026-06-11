# Research: sources/bpf-next/arch/loongarch/include/asm/alternative.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/alternative.h`
Purpose: C/inline-asm interface for runtime alternatives patching. Key items: defines packed `struct alt_instr`, exported patching symbols/functions, string-assembly macros that build original/replacement instruction blocks, and `alternative()` / `alternative_2()` inline asm helpers. Dependencies/integration: runtime code applies these patches based on CPU features. Risks/study: replacement lengths must not exceed padded original lengths; this header encodes the binary metadata ABI.
