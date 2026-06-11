# Research: sources/bpf-next/arch/x86/kernel/tboot.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/tboot.c`
- Purpose: runtime support for Intel TXT/tboot measured launch, shutdown, sleep hooks, protected DMAR retrieval, and debugfs log exposure.
- Important symbols/config: `tboot_probe()`, `tboot_shutdown()`, `tboot_sleep()`, `tboot_get_dmar_table()`, late init hook `tboot_late_init()`; gated by `CONFIG_ACPI_SLEEP` and `CONFIG_DEBUG_FS` for some features.
- Dependencies: boot params `tboot_addr`, fixmap/ioremap, e820, custom page tables for tboot shutdown trampoline, ACPI FADT/FACS data, CPU hotplug state hook.
- Integration role: optional measured-launch bridge between normal kernel runtime and tboot-provided shutdown/sleep services, plus DMA-protected DMAR access.
- Risks/study notes: custom page-table creation is low-level and failure panics; shutdown path switches CR3 and should not return; TXT heap walking in `tboot_get_dmar_table()` relies on packed binary layout and leaves mapping live intentionally.
