# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_services.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_services.c`
Service-string parsing and normalization layer. It maps strings like `sym`, `asym`, `dc`, `decomp`, `dcc` to a bitmask, validates concurrent-service count and hardware support via `hw_data->services_supported`, converts masks back to canonical strings, and derives composed service enums in `adf_get_service_enabled()`. Dependencies are the config DB, service-name constants, and hw-data support callbacks. Integration role: this file is the semantic gate between config text and hardware scheduling/capability code. Risks/study notes: order and deduplication matter; DCC is treated as an extended service and excluded by some hardware `services_supported()` implementations.
