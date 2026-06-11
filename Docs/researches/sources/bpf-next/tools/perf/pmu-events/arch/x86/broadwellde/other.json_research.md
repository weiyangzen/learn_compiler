# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/other.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/other.json`
- Purpose: small auxiliary event set for privilege-level cycle accounting and lock-duration pathologies not covered elsewhere.
- Important fields: standard event selector fields with `CounterMask`/`EdgeDetect` where needed.
- Key symbols/configuration: `CPL_CYCLES.RING0`, `.RING0_TRANS`, `.RING123` distinguish kernel vs non-kernel residency; `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` captures very expensive UC/split-lock behavior.
- Dependencies: kernel residency concepts overlap with system metrics in `bdwde-metrics.json` (`tma_info_system_kernel_*`), while lock-duration complements lock/cache events in `cache.json`.
- Integration role: fills gaps for OS-mode and lock-path analysis in the Broadwell-DE event set.
- Risks: privilege-cycle events are broad residency counters, not direct work attribution; split-lock/UC-lock events indicate severe pathologies but do not localize root cause by themselves.
