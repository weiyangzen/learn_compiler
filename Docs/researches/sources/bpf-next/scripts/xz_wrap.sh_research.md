# Research: sources/bpf-next/scripts/xz_wrap.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/xz_wrap.sh`
- Purpose: wrapper selecting architecture-tuned XZ compression parameters, especially BCJ filters and LZMA2 literal-position settings, for kernel image compression.
- Important symbols/configuration: `is_enabled()` reads `include/config/auto.conf`; architecture `case $SRCARCH` sets `ALIGN` and optional `BCJ`; `XZ_VERSION` gates new filters like `--arm64` and `--riscv`; final `exec` uses `--threads=1` and `dict=128MiB`.
- Dependencies/integration: depends on `XZ`, `SRCARCH`, config headers, and current XZ feature set. It aligns with decompressor expectations documented in comments.
- Risks/study notes: wrong arch/config detection hurts compression ratio or decompressor compatibility. Unknown arch falls back to guessed 2-byte alignment with only a warning.
