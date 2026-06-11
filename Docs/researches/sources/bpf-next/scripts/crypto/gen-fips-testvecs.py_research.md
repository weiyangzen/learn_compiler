# Research: sources/bpf-next/scripts/crypto/gen-fips-testvecs.py

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/crypto/gen-fips-testvecs.py`
- Purpose: emits C definitions for fixed FIPS self-test vectors, intended to generate `lib/crypto/fips.h`.
- Important symbols/config: hardcoded `fips_test_data` and `fips_test_key`; `print_static_u8_array_definition()` formats `static const u8 ...[] __initconst __maybe_unused`; produces HMAC-SHA1/256/512, SHA3-256, and AES-CMAC digests.
- Dependencies/integration: requires `python-cryptography` plus Python stdlib `hashlib`/`hmac`; generated output includes `<linux/fips.h>`.
- Risks: generation depends on external Python crypto package availability and behavior; hardcoded vectors mean any consumer ABI/name changes require generator updates.
- Study notes: the key is 16 bytes, so AES-CMAC here is AES-128 despite the generic naming.
