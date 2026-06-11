# Research: sources/bpf-next/arch/parisc/kernel/pdt.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/pdt.c`
- Purpose: firmware Page Deallocation Table support, used to discover and react to bad physical memory reported by PDC/PAT.
- Important symbols/configuration: `pdt_type` state machine (`PDT_NONE`, `PDT_PDC`, `PDT_PAT_NEW`, `PDT_PAT_CELL`), `pdt_status`, static `pdt_entry[]`, init path `pdc_pdt_init`, polling thread `pdt_mainloop`, and `arch_report_meminfo`. Polling interval shifts between `PDT_POLL_INTERVAL_DEFAULT` and `_SHORT`.
- Dependencies: PDC/PAT memory-reporting calls, memblock reservation, initrd bounds, optional `CONFIG_MEMORY_FAILURE`, procfs meminfo integration, and unwind/section/page-table helpers for address checks.
- Integration role: during boot it reserves bad pages so the kernel will not allocate them; later it spawns `kpdtd` to poll for new firmware-reported errors and escalate via `memory_failure()` or `soft_offline_page()`.
- Risks: behavior differs materially between PAT and non-PAT firmware formats; entry mask semantics depend on `pdt_type`; late errors are only fully handled with `CONFIG_MEMORY_FAILURE`; bad memory inside the kernel image or initrd is only reported, not repaired.
- Study notes: the file cleanly separates “discover table format,” “read current entries,” and “poll for new entries.” The `PDT_ADDR_*` macros are essential for decoding the packed firmware address/error bits.
