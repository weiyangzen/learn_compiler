# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/apei.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/apei.c`
- Purpose: bridges APEI/CPER error records with x86 MCE logging and persistent ERST storage.
- Important symbols: `apei_mce_report_mem_error()`, `apei_smca_report_x86_error()`, `apei_write_mce()`, `apei_read_mce()`, `apei_check_mce()`, `apei_clear_mce()`, and packed `struct cper_mce_record`.
- Dependencies/config: uses ACPI APEI/CPER/GHES/ERST APIs, `boot_cpu_has(X86_FEATURE_SMCA)`, MCE record prep helpers, and CPER GUID metadata constants.
- Integration role: lets corrected firmware-reported memory errors appear as synthetic MCEs; persists fatal MCEs into ERST for later retrieval, which `dev-mcelog.c` consumes on read.
- Risks/study notes: SMCA parser assumes the register array begins at `MCx_STATUS` and caps decoded registers to 15; memory-error synthesis is intentionally approximate (`status` hardcodes a fake memory-read signature) and only proceeds when physical address validation bits are present.
