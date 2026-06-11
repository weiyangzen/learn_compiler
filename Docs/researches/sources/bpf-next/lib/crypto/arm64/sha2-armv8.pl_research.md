# Research: sources/bpf-next/lib/crypto/arm64/sha2-armv8.pl

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha2-armv8.pl`
- Purpose: Perl generator for arm64 SHA-256 and SHA-512 implementations, including scalar, ARMv8 SHA-instruction, and NEON SHA-256 paths.
- Important symbols: parameterized `BODY_00_xx()` round emitter; `.LK256/.LK512` constant tables; generated `sha256_block_armv8`, `sha256_block_neon`, and shared scalar `sha{256,512}_block_data_order`; `unsha256()` emits raw instruction encodings when needed.
- Dependencies/config: keyed off output filename (`256` vs `512`), `__KERNEL__`, endianness, and `OPENSSL_armcap_P`.
- Integration role: generator for multiple arm64 SHA backends from a single template.
- Risks: output behavior depends on filename and external translator flavor; scalar/NEON/hardware paths coexist and are easy to confuse during maintenance.
- Study notes: the file is best read as a configurable template engine. The SHA-256 NEON path exists because some CPUs outperform the scalar path even without SHA instructions.
