# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_config.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_config.c`
Purpose: generates Gen4 default config for crypto-only, compression-only, or no-service modes, plus an initial service-selection default. Important symbols: `adf_crypto_dev_config()`, `adf_comp_dev_config()`, `adf_no_dev_config()`, `adf_gen4_dev_config()`, and `adf_gen4_cfg_dev_init()`. Dependencies: config DB helpers, `adf_get_service_enabled()`, service enums/macros, heartbeat config, and CPU/bank counts. Integration role: turns device service mode into concrete ring-bank assignments, instance counts, and default `ServicesEnabled` values. Risks/study notes: Gen4 crypto pairs asym/sym rings across adjacent banks (`i*2` and `i*2+1`); compression and crypto are mutually zeroed in these helpers, so mixed-mode behavior depends on higher-level service-selection policy.
