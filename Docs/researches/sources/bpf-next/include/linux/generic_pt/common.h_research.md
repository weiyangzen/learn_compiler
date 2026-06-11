# Research: sources/bpf-next/include/linux/generic_pt/common.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/generic_pt/common.h`
Purpose: shared data-model and feature-bit definitions for the new generic radix page-table framework used by multiple hardware page-table formats. Key symbols/configuration: `struct pt_common`, `enum pt_features`, `PT_TOP_LEVEL_*` encoding, and format-specific wrapper structs/feature bits for AMDv1, VT-d scalable mode, RISC-V, and x86-64. Dependencies/integration: purely structural/common-layer header for format implementations and higher-level algorithm code. Risks/study notes: `top_of_table` packs pointer and level into one word using low bits, so READ/WRITE_ONCE discipline is part of the contract; feature semantics like sign extension and dynamic top expansion are important for later algorithm code.
