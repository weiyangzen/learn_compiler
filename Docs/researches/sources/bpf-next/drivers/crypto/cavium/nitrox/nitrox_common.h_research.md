# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_common.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_common.h`
- Purpose: shared prototype hub for NITROX crypto, context allocation, request submission, and common SW resource setup.
- Important symbols/config: registration APIs, context pool APIs, device ref helpers, `nitrox_process_se_request`, tasklet/work handlers, and common SW init/cleanup.
- Integration/study notes: this header is the dependency seam between hardware/queue code and crypto front-ends; most interesting behavior is implemented elsewhere.
