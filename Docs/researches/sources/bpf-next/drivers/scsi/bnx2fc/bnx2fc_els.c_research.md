# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_els.c

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_els.c`
- Purpose: ELS/midpath request handling for offloaded sessions, including RRQ/REC/SRR recovery, ADISC/LOGO/RLS transmission, and response completion plumbing back into libfc.
- Important symbols/dependencies: `bnx2fc_initiate_els()` allocates an ELS command, builds `bnx2fc_mp_req` plus FC header, initializes a firmware middle-path task, queues it onto the session SQ, and arms timeout handling; `bnx2fc_process_els_compl()` copies the firmware response header/payload back into the request object and dispatches the callback.
- Integration/risk/study notes: this file is the bridge between libfc exchanges and firmware offload. Recovery paths aggressively use `BUG_ON`, spinlock drop/reacquire patterns, and reference-count juggling. Study the REC/SRR callbacks carefully: they branch on firmware error context, ABTS state, and tape-specific sequence-recovery support.
