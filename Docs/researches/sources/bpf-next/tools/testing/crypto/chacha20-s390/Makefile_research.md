# Research: sources/bpf-next/tools/testing/crypto/chacha20-s390/Makefile

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/crypto/chacha20-s390/Makefile`
- Purpose: builds the `test_cipher` kernel module against the running kernel.
- Important symbols/configuration: `obj-m += test_cipher.o`, `test_cipher-y := test-cipher.o`, recursive module build via `/lib/modules/$(uname -r)/build`.
- Dependencies: current kernel build tree with module build support.
- Integration role: scaffolding for the s390 ChaCha20 self-test module.
- Risks: tied to the running kernel build headers/config; no cross-build handling in visible rules.
- Study notes: standard external module Makefile, intentionally minimal.
