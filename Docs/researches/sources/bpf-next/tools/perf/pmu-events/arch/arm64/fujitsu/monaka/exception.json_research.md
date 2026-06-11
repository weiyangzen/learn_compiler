# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/exception.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/exception.json`
Maps standard ARM exception events for Monaka, including `EXC_TAKEN`, `EXC_RETURN`, `EXC_UNDEF`, `EXC_SVC`, aborts, IRQ/FIQ, `EXC_SMC`, and `EXC_HVC`. It depends entirely on `ArchStdEvent` names, so its role is compatibility declaration rather than custom behavior. Risk is low; the file adds no Monaka-specific trap detail beyond the generic taxonomy.
