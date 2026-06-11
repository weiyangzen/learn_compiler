# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_ras.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_ras.h`
Purpose/role: GEN6 QAT RAS register map and bit definitions for interrupt sources, masks, parity/error logs, CPP/TI/RI error status, and reset-state decoding. Important symbols: `ADF_GEN6_ERRSOU[0-3]`, `ADF_GEN6_ERRMSK[0-3]`, the many `*_MASK`/`*_BIT` macros, `ADF_GEN6_GENSTS_*`, and `adf_gen6_init_ras_ops()`.
Dependencies/integration: depends only on `linux/bits.h` plus an external `struct adf_ras_ops`; consumers use these offsets to program PMISC/MMIO error handling paths. Risks/study notes: this is ABI-level hardware description, so any wrong bit definition is catastrophic; note several “preserve existing bits” comments (`TIMISCCTL`) and naming asymmetry like `SFICMD` vs `IOSFCMD`, which are worth checking in the matching `.c` implementation.
