# Research: sources/bpf-next/arch/arm64/crypto/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/Makefile`
Purpose: Kbuild manifest for arm64 crypto objects. It maps Kconfig symbols to composite objects and the source files that form each module/object.

Important symbols/configuration: `obj-$(CONFIG_...) += ...` selects modules such as `sm4-ce-cipher.o`, `sm4-ce.o`, `ghash-ce.o`, `aes-ce-ccm.o`, `aes-ce-blk.o`, `aes-neon-blk.o`, `aes-neon-bs.o`; corresponding `foo-y := ...` lines list glue/core object members. Integration role is direct build-system realization of `crypto/Kconfig`.

Risks/study notes: module names separate “glue” and “core” consistently, showing the usual pattern of C registration/walk logic plus assembly or low-level core code. Mismatch between Kconfig select dependencies and object requirements would surface here as unresolved symbols or missing support.
