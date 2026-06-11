# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_config.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_config.c`
Purpose: synthesizes default kernel configuration entries for Gen2 crypto and compression instances. Important symbols: `adf_gen2_crypto_dev_config()`, `adf_gen2_comp_dev_config()`, `adf_gen2_dev_config()`, and many `ADF_*` config-string macros used to build per-instance keys. Dependencies: config database helpers (`adf_cfg_section_add`, `adf_cfg_add_key_value_param`), capability probes (`adf_hw_dev_has_crypto/compression`), CPU/bank counts, heartbeat config, and service-specific headers. Integration role: creates `Kernel`, `Accelerator0`, and `General` sections, populates ring layout/coalescing defaults, saves heartbeat config, then marks `ADF_STATUS_CONFIGURED`. Risks/study notes: ring numbers and sizes are hard-coded policy; instance count is `min(num_online_cpus(), banks)`, so topology changes affect exported config; failure paths log only coarse messages.
