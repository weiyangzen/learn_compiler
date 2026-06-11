# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_shared.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_shared.h`
Purpose/role: declarations for the GEN6 wrapper entry points exposed by `adf_gen6_shared.c`. Important symbols: forward declarations for `adf_hw_csr_ops`, `qat_migdev_ops`, `adf_accel_dev`, `adf_pfvf_ops`, plus the five public function prototypes.
Dependencies/integration: included by GEN6 device code that wants GEN4-backed common behavior without depending on GEN4 headers directly. Risks/study notes: no logic here; the main study value is identifying which subsystems GEN6 reuses unchanged from GEN4.
