# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_data.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_data.c`
Purpose: contains Gen2 hardware capability helpers, interrupt/error-correction setup, watchdog programming, and Gen2 compression-template builders. Important symbols: `adf_gen2_get_num_accels/aes()`, `adf_gen2_enable_error_correction()`, `adf_gen2_cfg_iov_thds()`, `adf_gen2_enable_ints()`, `adf_gen2_get_accel_cap()`, `adf_gen2_set_ssm_wdtimer()`, and `adf_gen2_init_dc_ops()`. Dependencies: PCI config reads, CSR access helpers, masks/offsets from `adf_gen2_hw_data.h`, and firmware compression request structures/macros. Integration role: wires low-level device capabilities and per-generation DC request formatting into shared QAT core code. Risks/study notes: capability derivation mixes PCI legfuses with straps/fuses and clears features conservatively; compression support only handles `QAT_DEFLATE`; watchdog/error-correction loops depend on accurate masks and counts.
