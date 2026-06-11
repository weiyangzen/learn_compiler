# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/copy-1.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/copy-1.s`
Purpose: fixture for copy/section-preservation tests. It places a text symbol, then a writable NOBITS section with reserved space.

Important symbols/configuration: `text_symbol`, `.section .post_text_reserve,"w", %nobits`, `.space 160`. The NOBITS reservation after text is the key detail.

Integration role: likely exercises objcopy behavior around section copying, gap preservation, and NOBITS handling. The section ordering is deliberate.

Risks/study notes: no runtime content in `.post_text_reserve`; tests depend on section headers rather than bytes.
