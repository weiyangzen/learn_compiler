# Research: sources/bpf-next/lib/crypto/sparc/sha256_asm.S

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sparc/sha256_asm.S`
- Purpose: SPARC64 SHA-256 compression routine using the `SHA256` opcode.
- Important symbols: exported `sha256_sparc64_transform`.
- Dependencies/integration: invoked through the header shim; supports aligned and unaligned input loading.
- Risks: unaligned path uses `faligndata` reconstruction and must preserve message word ordering exactly; only compression is implemented here.
- Study notes: structure mirrors the SHA-1 asm closely, which helps comparative review.
