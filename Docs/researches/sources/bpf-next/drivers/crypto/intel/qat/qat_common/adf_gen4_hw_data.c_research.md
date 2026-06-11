# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_data.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_data.c`
Purpose: central Gen4 hardware helper implementation spanning BAR IDs, init/power-up, interrupts, watchdog, ring reset/drain, service support, thread-to-arbiter mapping, ring-to-service mapping, compression request templates, and slice accounting. Important symbols: `adf_gen4_init_device()`, `adf_gen4_ring_pair_reset()`, `adf_gen4_bank_quiesce_coal_timer()`, `adf_gen4_bank_drain_start/finish()`, `adf_gen4_services_supported()`, `adf_gen4_init_thd2arb_map()`, `adf_gen4_get_ring_to_svc_map()`, `adf_gen4_init_dc_ops()`, `adf_gen4_init_num_svc_aes()`. Dependencies: PMISC/ETR CSR access, service enums, UOF metadata callbacks on `hw_data`, firmware compression config structs/macros, and rate-limiting data. Integration role: this file glues Gen4 hardware topology and firmware object layout into common runtime scheduling and transport code. Risks/study notes: many functions assume non-null `hw_data` callbacks; DCC mode uses a hard-coded arbiter map; bank coalescing wait time is derived from CSR fields and `clock_frequency`, so wrong clock data affects suspend/migration safety.
