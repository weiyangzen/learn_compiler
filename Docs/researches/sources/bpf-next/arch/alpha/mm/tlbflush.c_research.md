# Research: sources/bpf-next/arch/alpha/mm/tlbflush.c

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/mm/tlbflush.c`
Alpha-specific helper `migrate_flush_tlb_page()` for migration/compaction paths, combining mm-context/ASN handling with immediate per-page invalidation. UP path uses `flush_tlb_current`/`flush_tlb_other` plus `tbi`; SMP path synchronously runs `ipi_flush_mm_and_page()` on all CPUs and then opportunistically clears remote `mm->context[cpu]` when `mm_users <= 1`. Integration role is stronger-than-lazy shootdown semantics for migrated pages. Risks: this is recent-looking code with SMP coordination complexity, dependence on `asn_lock`, and possible sensitivity to stale `NR_CPUS` iteration.
