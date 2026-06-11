# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/data-fabric.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/data-fabric.json`
Purpose: large Zen 5 Data Fabric PMU event catalog for socket/DRAM, IO root complex, core-fabric interface, and cross-socket link traffic. It is the raw counter namespace that higher-level bandwidth metrics consume.

Important symbols/configuration: every entry is an `EventName` plus `EventCode`, `UMask`, `PerPkg: "1"`, and `Unit: "DFPMC"`. Naming is systematic by direction/scope/channel, e.g. `local_or_remote_socket_read_data_beats_dram_[0-11]`, `*_io_[0-7]`, `*_cfi_[0-15]`, `*_link_[0-5]`. Counter semantics vary by interface: DRAM and IO beats are described as 64-byte beats; CFI inbound is 32-byte beats while CFI outbound is 64-byte beats.

Dependencies/integration: `recommended.json` aggregates many of these per-channel counters into package-level bandwidth metrics by summing all indexed events and dividing by `duration_time`. The consistent suffix numbering is what makes those formulas practical.

Risks: this file is extremely repetition-heavy, so off-by-one channel omissions, wrong `UMask`, or mismatched beat-width assumptions are easy to introduce and hard to eyeball. Metric scale units downstream depend on the byte width in descriptions; mixing 32-byte and 64-byte beat families incorrectly would skew reported MB/s.

Study notes: the key structure is not individual entries but the taxonomy: local vs remote vs combined, read vs write, DRAM vs IO vs CFI vs link, and interface fanout counts. Verify any future metric against the correct family and beat width.
