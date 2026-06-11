# Research: sources/binutils-gdb/sim/iq2000/arch.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/arch.h`
- Purpose: generated architecture-wide constants and enums for IQ2000.
- Key symbols/config: declares big-endian target (`TARGET_BIG_ENDIAN 1`), width aliases (`WI`, `UWI`, `AI`, `IAI`), `MODEL_TYPE` with only `MODEL_IQ2000`, and `UNIT_TYPE` with one execution unit.
- Dependencies/integration: foundational generated header used by CPU/model/decode layers to agree on widths and model/unit numbering.
- Risks/study notes: highly declarative; the single-model/single-unit setup explains why later timing/model code is repetitive and simple.
