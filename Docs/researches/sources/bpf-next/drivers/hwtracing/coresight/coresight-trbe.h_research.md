# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-trbe.h

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trbe.h`
- Purpose: inline hardware/sysreg helper layer for TRBE, wrapping availability checks, status decoding, and pointer programming.
- Important symbols: `is_trbe_available()`, `is_trbe_enabled()`, `get_trbe_ec()/get_trbe_bsc()`, IRQ/status predicates (`is_trbe_irq`, `is_trbe_wrap`, `is_trbe_abort`), pointer getters/setters for `TRBPTR`, `TRBLIMITR`, `TRBBASER`.
- Dependencies/integration: consumed by `coresight-trbe.c`; depends on arm64 sysreg definitions/macros, perf PMU headers, and CoreSight ETM perf plumbing.
- Risks/study notes: these helpers embed invariants with `WARN_ON()`, so callers rely on them as sanity checks as much as accessor wrappers. Pointer alignment requirements are enforced here.
