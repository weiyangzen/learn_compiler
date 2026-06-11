# Research: sources/binutils-gdb/ld/emulparams/d30v_o.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/d30v_o.sh`
Purpose: D30V split text/data memory configuration. Key config: same address map as `d30v_e.sh` but `TEXT_MEMORY=text`, `DATA_MEMORY=data`, `BSS_MEMORY=data`, and section permission annotations differ. Dependencies/integration: alternative board/profile layout over the same generic template. Risks/study: small diff materially changes memory placement.
