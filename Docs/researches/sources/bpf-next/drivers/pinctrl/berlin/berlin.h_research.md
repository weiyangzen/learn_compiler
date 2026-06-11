# Research: sources/bpf-next/drivers/pinctrl/berlin/berlin.h

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/berlin.h`
Purpose: Public descriptor format and helper macros for Berlin-family SoC tables. Important symbols: `struct berlin_desc_function`, `struct berlin_desc_group`, `struct berlin_pinctrl_desc`; macros `BERLIN_PINCTRL_GROUP`, `BERLIN_PINCTRL_FUNCTION`, and `BERLIN_PINCTRL_FUNCTION_UNKNOWN` let SoC files declare compact static tables; probe prototypes expose both syscon-backed and explicit-regmap entrypoints. Integration role: shared ABI between declarative SoC files and `berlin.c`. Study notes: `functions` is stored as a pointer to a compound literal array, so the SoC tables rely on static storage duration from file-scope initializers.
