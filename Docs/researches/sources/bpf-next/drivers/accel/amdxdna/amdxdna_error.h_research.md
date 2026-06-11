# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_error.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_error.h`
- Purpose: compact encoding scheme for AIE-critical error IDs and extra row/column location metadata.
- Key symbols/config: driver/severity/class constants, `amdxdna_error_num`, `amdxdna_error_module`, `AMDXDNA_ERROR_ENCODE()`, and `AMDXDNA_EXTRA_ERR_ENCODE()`.
- Dependencies/integration: header-only; intended for async error reporting paths not shown here.
- Risks/study notes: enums expose only a small fixed taxonomy and collapse severity/class to constants in the macro, so extensibility depends on adding new masks/macros rather than data-driven formatting.
