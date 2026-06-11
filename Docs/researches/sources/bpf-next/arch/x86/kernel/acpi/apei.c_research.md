# Research: sources/bpf-next/arch/x86/kernel/acpi/apei.c

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/apei.c`
Purpose: x86 APEI hooks for corrected machine-check firmware-first enablement and CPER error reporting. Important symbols: `arch_apei_enable_cmcff()`, `arch_apei_report_mem_error()`, `arch_apei_report_x86_error()`, calls to `mce_save_apei_thr_limit()`, `mce_disable_bank()`, `apei_mce_report_mem_error()`, `apei_smca_report_x86_error()`. Dependencies/integration: depends on ACPI HEST structures and x86 MCE/SMCA support, and plugs into generic APEI via arch callbacks. Risks/study notes: behavior is heavily `CONFIG_X86_MCE`-gated; `arch_apei_enable_cmcff()` returns `1` in most cases to stop/indicate parsing progress, so callers need to understand that nonzero is not simple failure here.
