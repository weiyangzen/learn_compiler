# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_ras.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_ras.c`
Purpose: implements Gen4 RAS enable/disable flows and full interrupt-side decoding/clearing of correctable, uncorrectable, and fatal hardware errors across AE, CPP, TI/RI, SSM, ARAM, ATU, and slice blocks. Important symbols: `adf_gen4_enable_ras()`, `adf_gen4_disable_ras()`, `adf_gen4_handle_interrupt()`, and a large set of `adf_handle_*` helpers that increment `ADF_RAS_ERR_CTR_INC()`. Dependencies: PMISC/ARAM CSR access, device error masks from `GET_ERR_MASK()`, AE masks, and the dense register map in `adf_gen4_ras.h`. Integration role: this is the main Gen4 reliability/error-policy engine consumed through `adf_ras_ops`. Risks/study notes: reset policy is distributed across many helpers via `bool reset_required`; some handlers only log and count, others request reset, so downstream recovery behavior depends on the exact bit path.
