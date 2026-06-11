# Research: sources/bpf-next/arch/arm/mach-pxa/sharpsl_pm.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/sharpsl_pm.h`
Declares the ABI between generic SharpSL PM code and board code: `sharpsl_charger_machinfo`, battery threshold/stat structs, charge-mode/flag constants, MAX1111 channel IDs, LED state constants, and exported `sharpsl_pm`/helper prototypes. Integration-wise this header is the contract spitz/corgi-style machine files must satisfy; study the callback semantics carefully because most runtime behavior in `sharpsl_pm.c` is delegated through them.
