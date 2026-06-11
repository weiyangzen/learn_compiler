# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/Makefile

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/Makefile`
- Purpose: build rules for Guarded Control Stack selftests.
- Important config: `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `LDLIBS+=-lpthread`; `basic-gcs` is built `-nostdlib -nostdinc -static` against nolibc; selected asm binaries use direct `$(CC) -nostdlib`.
- Dependencies: shared `../../lib.mk`, nolibc include path, system `usr/include`.
- Integration role: enforces low-level/no-libc builds where dynamic linker/toolchain GCS interaction would be a confounder.
- Risks/study notes: build flags are part of the test design here, not incidental; `gcs-stress-thread`, `gcspushm`, and `gcsstr` intentionally avoid libc entirely.
