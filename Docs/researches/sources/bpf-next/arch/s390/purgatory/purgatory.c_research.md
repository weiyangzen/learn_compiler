# Research: sources/bpf-next/arch/s390/purgatory/purgatory.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/purgatory/purgatory.c`
Implements the digest verification called from assembly purgatory code. `verify_sha256_digest()` walks `purgatory_sha_regions`, hashes them with `sha256_*`, and compares against `purgatory_sha256_digest`; dependencies are the crypto SHA-256 implementation and symbols supplied by the purgatory image. Integration role is integrity verification before entering the next kernel; risk is that every region slot is hashed exactly as present, so correctness depends on external population of `purgatory_sha_regions`.
