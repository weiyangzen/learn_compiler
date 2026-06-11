# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/uncore-other.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/uncore-other.json`
Single-entry file defining `UNC_CLOCK.SOCKET`, a fixed uncore clock counter. Its important configuration is `Counter: "FIXED"`, `EventCode: "0xff"`, `PerPkg: "1"`, and `Unit: "CLOCK"`. Integration role is providing a timing denominator for package-scope uncore analyses. Risk is mostly interpretation: it counts UCLK cycles, not core cycles or TSC. Study notes: despite its size, it is ABI-relevant because tooling must bind it to the `CLOCK` uncore PMU.
