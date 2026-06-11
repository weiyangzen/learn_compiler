# Research: sources/bpf-next/arch/arc/lib/strcmp-archs.S

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/lib/strcmp-archs.S`
Purpose: newer ARC `strcmp` that fast-paths word-aligned strings and falls back to byte comparison for misaligned inputs. Key symbols are `ENTRY_CFI(strcmp)`, `.LwordLoop`, `.LfoundNULL`, `.Lcharloop`, and the null-byte detector using `0x01010101`/rotated mask `r11`. It depends on ARC endianness conditionals and ABI linkage macros; integration role is a generic arch string primitive likely shared across ARC variants. Risk/study note: return-value synthesis is sign-only (`1` or `1<<31` on compare paths, byte subtraction on char path), so study how ARC kernel callers interpret `strcmp` semantics rather than exact magnitude.
