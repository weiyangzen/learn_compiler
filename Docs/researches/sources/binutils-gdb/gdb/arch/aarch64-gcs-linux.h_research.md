# Research: sources/binutils-gdb/gdb/arch/aarch64-gcs-linux.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-gcs-linux.h`
- Purpose: Linux ABI constants for AArch64 Guarded Control Stack support.
- Important symbols: `AARCH64_HWCAP_GCS`, `AARCH64_SEGV_CPERR`, shadow-stack `prctl` flags, `AARCH64_LINUX_SIZEOF_GCS_REGSET`.
- Dependencies/integration: feeds Linux feature detection, signal interpretation, regset parsing, and shadow-stack control.
- Risks: these values are ABI-critical; a mismatch would corrupt regset decoding or mis-handle fault/status bits.
- Study notes: complements generic GCS support with Linux-only numbers.
