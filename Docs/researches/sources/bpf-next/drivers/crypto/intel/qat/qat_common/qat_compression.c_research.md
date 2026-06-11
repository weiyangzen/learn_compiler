# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_compression.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_compression.c`
- Purpose: QAT compression service lifecycle for one accelerator device. It allocates per-device compression instances, creates TX/RX rings from config, tracks instance refcounts, and plugs into the ADF service event system.
- Important symbols: `qat_compression_get_instance_node()` picks the least-loaded started device and least-used instance, with extra capability filtering for `QAT_ZSTD`/`QAT_LZ4S`; `qat_compression_create_instances()` reads `ADF_NUM_DC` and per-instance `ADF_DC*` ring config keys; `qat_compression_alloc_dc_data()` allocates a shared overflow/skid DMA buffer of `QAT_COMP_MAX_SKID`.
- Dependencies: ADF device manager/service APIs, config store (`adf_cfg_get_param_value()`), transport rings (`adf_create_ring()`/`adf_remove_ring()`), firmware message sizes from `icp_qat_fw.h`, and compression callbacks declared elsewhere (`qat_comp_alg_callback`).
- Integration role: runs on `ADF_EVENT_INIT`/`ADF_EVENT_SHUTDOWN`, stores instances on `accel_dev->compression_list`, and shares `accel_dev->dc_data` with all instances.
- Risks: `qat_compression_create_instances()` returns directly on several mid-loop failures instead of unwinding through `err`, so partially created instances/rings can leak; `qat_compression_alloc_dc_data()` frees `dc_data` with `devm_kfree()` even though it was allocated with `kzalloc_node()`, which is inconsistent and worth auditing.
- Study notes: the load-balancing policy is refcount-based, not per-ring depth based; NUMA preference is best-effort and falls back to any started device.
