# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptvf.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf.h`
- Purpose: VF-side state definitions for queueing, pending completions, mailbox state, and crypto request plumbing.
- Important symbols/config: default queue sizing/timeouts, interrupt bit masks, `struct command_chunk`, `command_queue`, `pending_entry`, `pending_queue`, `struct cpt_vf`, and function prototypes for mailbox, request, and algorithm layers.
- Integration/risk: this is the central VF software model used by `cptvf_main.c`, `cptvf_reqmanager.c`, and `cptvf_algs.c`. The design is effectively single-queue (`CPT_NUM_QS_PER_VF 1`) even though many helpers are written as if multiple queues might exist.
