# Research: sources/bpf-next/fs/crypto/Makefile

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/crypto/Makefile`
Purpose: defines the fscrypt object composition. Core objects include `crypto.o`, `fname.o`, key/policy/hook code, with `bio.o` only when `CONFIG_BLOCK` and `inline_crypt.o` only when inline crypto is enabled. Integration role: indicates separation between data-path crypto, filename crypto, policy/key plumbing, and block-device helpers.
