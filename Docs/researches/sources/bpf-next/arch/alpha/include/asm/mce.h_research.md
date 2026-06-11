# Research: sources/bpf-next/arch/alpha/include/asm/mce.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/mce.h`
Purpose: common machine-check logout frame schemas for Alpha, especially EV5/EV6. Key symbols: `struct el_common`, `el_common_EV5_uncorrectable_mcheck`, `el_common_EV6_mcheck`. Depends on PAL/firmware error-frame format. Role: shared binary layout used by platform-specific machine-check handlers. Risks/study: fields are raw hardware/PAL snapshots, not normalized abstractions.
