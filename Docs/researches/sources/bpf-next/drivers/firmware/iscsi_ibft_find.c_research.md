# Research: sources/bpf-next/drivers/firmware/iscsi_ibft_find.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/iscsi_ibft_find.c`
Purpose: legacy low-memory scanner that finds and reserves the iBFT physical region when ACPI is not used. Important symbols are exported `ibft_phys_addr` and `reserve_ibft_region()`, which scans `IBFT_START..IBFT_END` in 16-byte increments while skipping VGA memory. Dependencies: early remap, memblock reserve, EFI boot-state check, and architecture memory constants. Integration role: boot-time discovery path for non-UEFI systems or explicit legacy fallback. Risks/study notes: signature matching is heuristic and length validation only checks that the table stays below 1 MiB.
