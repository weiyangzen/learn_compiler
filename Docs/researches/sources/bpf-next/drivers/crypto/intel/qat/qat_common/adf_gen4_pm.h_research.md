# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pm.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pm.h`
Purpose: defines Gen4 PM register offsets, bitfields, defaults, and exported helpers. Important symbols: `enum qat_pm_host_msg`, PM interrupt/status bits, payload masks, idle filter constants, and `adf_gen4_enable_pm()/adf_gen4_handle_pm_interrupt()`. Dependencies: Linux bit macros and optional debugfs hook `adf_gen4_init_dev_pm_data()`. Integration role: shared PM ABI for PM runtime code and PM debugfs. Risks/study notes: several masks are field extractors for firmware-returned admin structures, not just MMIO registers.
