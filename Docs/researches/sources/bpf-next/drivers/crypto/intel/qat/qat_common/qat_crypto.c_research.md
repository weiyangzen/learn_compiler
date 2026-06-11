# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_crypto.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_crypto.c`
- Purpose: QAT crypto service lifecycle for symmetric and asymmetric rings. It creates per-device crypto instances, chooses instances by NUMA/load, and registers an ADF service handler.
- Important symbols: `qat_crypto_get_instance_node()` selects the least-loaded started device and least-used instance; `qat_crypto_vf_dev_config()` rejects non-default PF ring/service maps before calling `dev_config`; `qat_crypto_create_instances()` reads `ADF_NUM_CY` and per-instance `ADF_CY*` bank/size/ring keys.
- Dependencies: ADF config/transport/service APIs, Gen2 ring/service map constants, firmware request/response sizes, and callbacks `qat_alg_callback`/`qat_alg_asym_callback`.
- Integration role: populates `accel_dev->crypto_list` with instances containing symmetric (`sym_*`) and PKE (`pke_*`) rings; invoked from ADF `INIT` and `SHUTDOWN` events.
- Risks: ring sizes from config are halved before use (`>> 1`) for both symmetric and asymmetric queues, so misreading config units would cause undersized rings; the VF config path hard-fails on unsupported PF mappings instead of degrading.
- Study notes: unlike compression, the create path consistently unwinds via `goto err`, so the error handling here is cleaner.
