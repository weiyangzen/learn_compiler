# Research: sources/bpf-next/lib/zlib_dfltcc/dfltcc_inflate.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_dfltcc/dfltcc_inflate.c`
- Hardware inflate implementation/hook for s390: checks capability, resets DFLTCC state, optionally disables hardware fallback before use, issues XPND, and maps hardware progress into inflate state-machine actions.
- Important symbols are `dfltcc_can_inflate()`, `dfltcc_reset_inflate_state()`, `dfltcc_inflate_disable()`, `dfltcc_xpnd()`, and `dfltcc_inflate()`; it depends on `inflate.h` and `dfltcc_util.h`.
- Key risk is partial-use behavior: once hardware inflate has consumed data, software fallback is no longer allowed, so control-flow around `Z_BLOCK`, `Z_PACKET_FLUSH`, `state->last`, and `param->nt/hl/cf` is correctness-critical.
