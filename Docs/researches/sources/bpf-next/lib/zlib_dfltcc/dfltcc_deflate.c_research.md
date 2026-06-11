# Research: sources/bpf-next/lib/zlib_dfltcc/dfltcc_deflate.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_dfltcc/dfltcc_deflate.c`
- Hardware deflate implementation/hook for s390: decides if DFLTCC is usable, initializes tuning, issues GDHT/CMPR calls, translates zlib stream state to/from hardware state, and manages software-inserted EOB handling.
- Key symbols are `dfltcc_can_deflate()`, `dfltcc_reset_deflate_state()`, `dfltcc_deflate()`, `send_eobs()`, and the internal `dfltcc_gdht()` / `dfltcc_cmpr()` helpers; it depends on `defutil.h`, `dfltcc_util.h`, and the stream/state definitions from deflate.
- Risks are concentrated in mixed hardware/software block handling: masked input, `param->bcf/bhf/cf` transitions, pending-bit reconciliation, and the assumption that software can safely resume block finishing after hardware compression.
