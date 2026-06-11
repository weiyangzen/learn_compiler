# Research: sources/bpf-next/fs/udf/udfend.h

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/udfend.h`
- **Purpose:** Little-endian conversion helpers for UDF on-disk address and extent structs.
- **Key symbols:** `lelb_to_cpu()` / `cpu_to_lelb()` for logical block addresses; `lesa_to_cpu()` / `cpu_to_lesa()` for short allocation descriptors; `lela_to_cpu()` / `cpu_to_lela()` for long descriptors; `leea_to_cpu()` for extent descriptors.
- **Dependencies / integration:** Used throughout mount, directory, and partition code whenever raw `ecma_167` structs cross the CPU/on-disk boundary.
- **Risks / study notes:** Small but fundamental. It reduces repetitive endian handling and is worth checking first when tracing block-address interpretation bugs.
