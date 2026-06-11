# Research: sources/bpf-next/lib/crypto/powerpc/sha1-powerpc-asm.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/sha1-powerpc-asm.S`
Generic PPC SHA-1 block transform `powerpc_sha_transform`, using macro-rolled register rotation (`RA/RB/...`) and 16-word schedule reuse across 80 rounds. Dependencies are standard PPC asm helpers and endian-aware `LWZ`; integration role is the non-SPE fallback in `sha1.h`, with risks concentrated in schedule update macros and the manual final state accumulation.
