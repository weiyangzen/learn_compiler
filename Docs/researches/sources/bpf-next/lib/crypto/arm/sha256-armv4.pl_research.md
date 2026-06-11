# Research: sources/bpf-next/lib/crypto/arm/sha256-armv4.pl

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha256-armv4.pl`
- Purpose: Perl code generator that emits multiple SHA-256 implementations for arm32: scalar ARMv4/ARMv7, NEON, and ARMv8-instruction-assisted paths.
- Important symbols: `BODY_00_15()` and `BODY_16_XX()` generate scalar round code; `Xupdate()`/`Xpreload()` synthesize NEON message schedule logic; `unsha256()` emits raw instruction encodings for `sha256h`, `sha256h2`, `sha256su0`, `sha256su1` when assemblers lack support.
- Dependencies/config: output adapts to `__KERNEL__`, `__ARM_ARCH__`, `__ARM_MAX_ARCH__`, endianness, Thumb2, and optional `OPENSSL_armcap_P`.
- Integration role: source-of-truth generator for a family of generated `.S` files; also embeds runtime dispatch in non-kernel builds.
- Risks: generated code is architecture- and assembler-version-sensitive; instruction encoding fallback is powerful but opaque. Kernel and OpenSSL/non-kernel behaviors diverge in several places.
- Study notes: separate the file mentally into three generators: scalar baseline, NEON path, and ARMv8 SHA extension path. The Perl is mostly structured assembly templating, not algorithmic Perl.
