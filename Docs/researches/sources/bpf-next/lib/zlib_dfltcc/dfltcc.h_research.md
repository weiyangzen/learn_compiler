# Research: sources/bpf-next/lib/zlib_dfltcc/dfltcc.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_dfltcc/dfltcc.h`
- Central DFLTCC ABI/config header: declares facility constants, parameter-block layouts, the combined `dfltcc_state` / `dfltcc_deflate_state`, alignment helpers, and `is_dfltcc_enabled()`.
- Important symbols include `struct dfltcc_param_v0`, `struct dfltcc_qaf_param`, `GET_DFLTCC_STATE()`, tuning constants like `DFLTCC_BLOCK_SIZE`, and compile-time size/offset assertions.
- Integration/risk notes: this file hard-codes the hardware interface contract and memory layout; mistakes here would break both inline assembly and workspace overlay assumptions, so it is the main binary-tooling-relevant header in the DFLTCC subset.
