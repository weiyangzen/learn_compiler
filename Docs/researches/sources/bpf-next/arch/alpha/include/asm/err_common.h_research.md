# Research: sources/bpf-next/arch/alpha/include/asm/err_common.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/err_common.h`
Purpose: common Alpha machine-check/error-log packet classes, SCB vectors, and generic subpacket header format. Key symbols: `SCB_Q_*`, `MCHK_DISPOSITION_*`, `EL_CLASS__*`, `union el_timestamp`, `struct el_subpacket`. Depends on basic integer types; role is the shared schema for parsers of firmware/PAL error logs. Risks/study: these are binary layout definitions; type/class constants are part of a de facto on-wire/on-log ABI.
