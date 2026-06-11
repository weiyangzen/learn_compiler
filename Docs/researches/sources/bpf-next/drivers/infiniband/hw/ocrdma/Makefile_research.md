# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/Makefile

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/Makefile`
- Purpose: build recipe for the `ocrdma` driver objects.
- Important symbols/config: adds Emulex benet include path via `ccflags-y`; builds `ocrdma.o` from `ocrdma_main.o`, `ocrdma_verbs.o`, `ocrdma_hw.o`, `ocrdma_ah.o`, and `ocrdma_stats.o`.
- Dependencies: source-level include dependency on `drivers/net/ethernet/emulex/benet`.
- Integration role: shows that AH handling and stats are separate compilation units under one module.
- Risks: private NIC include dependency means header/API drift in benet can break build compatibility.
- Study notes: only five objects are listed, so major functionality is expected to be concentrated in those files.
