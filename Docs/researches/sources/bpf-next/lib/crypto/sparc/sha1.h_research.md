# Research: sources/bpf-next/lib/crypto/sparc/sha1.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sparc/sha1.h`
- Purpose: SPARC64 SHA-1 block compression dispatch using crypto opcodes.
- Important symbols/config: static key `have_sha1_opcodes`; `sha1_blocks()` and `sha1_mod_init_arch()`.
- Dependencies/integration: hooks into generic `sha1.c`; probes `HWCAP_SPARC_CRYPTO` and `CFR_SHA1`.
- Risks: accelerated transform assumes the asm function can handle the provided state/data layout; logging on enablement is visible side effect.
- Study notes: this follows the same pattern as the s390 and other SPARC hash shim headers, but uses SPARC opcode probing instead of CPACF queries.
