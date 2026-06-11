# Research: sources/bpf-next/include/dt-bindings/clock/rk3066a-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3066a-cru.h`
Purpose: RK3066A subtype overlay for reset IDs. Key symbols: additional `SRST_*` indices only. Dependencies: includes `rk3188-cru-common.h`. Integration: inherits shared clock IDs from RK3188 common definitions and overrides/extends reset mapping for RK3066A. Risks/study: this header is incomplete by design; consumers need the common include for the full namespace.
