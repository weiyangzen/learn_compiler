# Research: sources/bpf-next/lib/crypto/tests/aes_cbc_macs_kunit.c

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/tests/aes_cbc_macs_kunit.c`
- Purpose: KUnit suite for AES-CMAC, AES-XCBC-MAC, and AES-CBC-MAC correctness plus optional benchmarking.
- Important symbols: suite init/exit, template adapters `aes_cmac_*withtestkey`, explicit RFC tests `test_aes_cmac_rfc4493`, `test_aes_xcbcmac_rfc3566`, `test_aes_cbcmac_rfc3610`.
- Dependencies/integration: depends on `<crypto/aes-cbc-macs.h>`, generated CMAC vectors, and `hash-test-template.h`; exports as KUnit suite `aes_cbc_macs`.
- Risks: suite init seeds a fixed derived test key via helper randomness; correctness of broad CMAC coverage depends partly on shared template behavior not shown here.
- Study notes: XCBC-MAC testing is intentionally minimal because only key setup differs from CMAC; CBC-MAC test checks both trailing-zero insensitivity up to block boundary and incremental updates.
