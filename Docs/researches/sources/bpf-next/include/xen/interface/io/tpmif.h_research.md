# Research: sources/bpf-next/include/xen/interface/io/tpmif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/tpmif.h`
Purpose: very small vTPM v2 shared-page protocol with an explicit Xenbus state-machine description. Important symbols are `enum vtpm_shared_page_state` and `struct vtpm_shared_page` with `length`, `state`, `locality`, `nr_extra_pages`, and trailing `extra_pages[]`; integration role is command/response exchange and cancellation over a shared grant-backed page rather than a generic ring. Risks/study notes: backend/frontend are only allowed to drive specific state transitions, extra-page grants make packet size variable, and misuse of `SUBMIT`/`CANCEL`/`FINISH` sequencing could stall the protocol.
