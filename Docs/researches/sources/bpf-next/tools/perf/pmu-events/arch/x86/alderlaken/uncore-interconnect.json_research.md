# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/uncore-interconnect.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/uncore-interconnect.json`
Defines uncore arbiter/interconnect events with `Unit: "ARB"` and `PerPkg: "1"`. Key symbols include tracker request/occupancy families such as `UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_REQ_TRK_REQUEST.DRD`, `UNC_ARB_REQ_TRK_OCCUPANCY.DRD`, plus deprecated/experimental aliases like `UNC_ARB_DAT_REQUESTS.RD` and `UNC_ARB_IFA_OCCUPANCY.ALL`. Integration role is package-scope interconnect monitoring, separate from core PMU data. Risks: many names are aliases or marked `Experimental`, and occupancy events are cycle-accumulating while request events are transaction counts, so derived ratios need careful normalization. Study notes: the comments explicitly distinguish “allocated/request count” vs “each cycle counts number of valid entries.”
