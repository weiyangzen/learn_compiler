# Research: sources/bpf-next/include/linux/sched/isolation.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/isolation.h`
Purpose: CPU isolation / housekeeping API for scheduler-adjacent code. It models different housekeeping domains and exposes helpers for selecting usable CPUs.
Key symbols: `enum hk_type`, `housekeeping_any_cpu()`, `housekeeping_cpumask()`, `housekeeping_enabled()`, `housekeeping_affine()`, `housekeeping_test_cpu()`, `housekeeping_update()`, `housekeeping_cpu()`, `cpu_is_isolated()`.
Integration / risks / study notes: semantics differ between boot-time isolcpus domains and stricter runtime subsets; `HK_TYPE_DOMAIN` vs `HK_TYPE_DOMAIN_BOOT` matters. Static-key fastpath means many callers see “all CPUs housekeeping” unless isolation is actually overridden.
