# Research: sources/bpf-next/arch/arm64/include/asm/alternative-macros.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/alternative-macros.h`
- Purpose: Defines the arm64 alternatives patching DSL for both C inline asm and pure assembly, including callback-based alternatives.
- Important symbols/config: `ALTINSTR_ENTRY`, `ALTERNATIVE`, `ALTERNATIVE_CB`, `alternative_if/_else/_endif`, `ARM64_CB_SHIFT`, and C helpers `alternative_has_cap_likely/unlikely`. Dependencies include cpucap numbering, instruction-size assumptions, and `.altinstructions` section layout. Risks/study notes: replacement instruction lengths must match original lengths exactly; callback cpucaps are overloaded with `ARM64_CB_BIT`, so cap-space limits are enforced at compile time.
