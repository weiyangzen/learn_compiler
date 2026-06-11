# Research: sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/sys/uncore.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/sys/uncore.json`
- Purpose and symbols: System-level uncore test definitions for `sys_ddr_pmu`, `sys_ccn_pmu`, and `sys_cmn_pmu`, using three different code-key fields: `EventCode`, `ConfigCode`, and `EventidCode` plus `NodeType`.
- Dependencies and integration: This file validates perf support for PMU-specific encoding schemas and `Compat` matching rules, including plain values and regex-like patterns such as `(434|436|43c|43a).*`.
- Risks and study notes: The variation in encoding keys is the main study point; loaders must dispatch on field names rather than assuming `EventCode`. `Compat` values appear semantically different across entries, so compatibility matching is PMU-specific, not globally uniform.
