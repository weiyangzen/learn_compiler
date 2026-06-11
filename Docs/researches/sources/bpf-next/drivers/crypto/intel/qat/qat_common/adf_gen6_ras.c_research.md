# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_ras.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_ras.c`
Purpose: implements Gen6 RAS setup and interrupt decoding for ERRSOU0-3, with Gen6-specific fatal/correctable policy and a final reset decision based on `GENSTS`. Important symbols: `adf_gen6_enable_ras()`, `adf_gen6_disable_ras()`, `adf_gen6_handle_interrupt()`, per-block handlers for AE/CPP/TI/RI/SSM/CFC/ATU/RLT/VFLR, and `adf_gen6_is_reset_required()`. Dependencies: Gen6 register/mask definitions from `adf_gen6_ras.h`, CSR helpers, `FIELD_GET`, AE masks, and RAS counters. Integration role: Gen6 analogue of the Gen4 RAS engine, but with a distinct, apparently simplified SSM/error model and explicit post-interrupt reset classification. Risks/study notes: many handlers do not return booleans; reset policy is centralized in `GENSTS` rather than accumulated from individual faults, so study of `ADF_GEN6_GENSTS_*` semantics is key to understanding recovery behavior.
