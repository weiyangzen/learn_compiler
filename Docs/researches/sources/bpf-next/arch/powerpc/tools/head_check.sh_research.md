# Research: sources/bpf-next/arch/powerpc/tools/head_check.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/head_check.sh`
- Purpose: verifies that fixed-location 64-bit head code has not been shifted by linker-inserted branch stubs.
- Important symbols/config: checks `_stext`, `start_first_256B`, `text_start`, and `start_text` from `nm` output stored in a temp file.
- Dependencies: supplied `nm`, target `vmlinux`, shell text processing.
- Integration role: protects fragile early boot / exception entry layout assumptions described in the extensive header comment.
- Risks: it uses a fixed temp filename `.tmp_symbols.txt`, so parallel invocation could conflict. The check is only as good as the expected symbol conventions.
- Study notes: the comment block is substantive subsystem documentation; it explains why linker stubs are toxic before `r2`/TOC setup.
