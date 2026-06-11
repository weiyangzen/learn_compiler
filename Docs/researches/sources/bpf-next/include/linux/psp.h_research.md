# Research: sources/bpf-next/include/linux/psp.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psp.h`
Purpose: common low-level PSP mailbox bit definitions and physical-address translation helper. Key symbols are `__psp_pa(x)` (using SME-aware address translation on x86) plus `PSP_CMDRESP_*`, `PSP_DRBL_MSG`, and `PSP_DRBL_RING` bit definitions. Integration is shared infrastructure for PSP mailbox protocols; study note is that the header explicitly warns some mailboxes have divergent bit meanings and should layer local definitions.
