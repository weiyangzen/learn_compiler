# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/zicfilp-unlabeled-plt.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/zicfilp-unlabeled-plt.s`
Purpose: tests GNU property note emission for RISC-V `Zicfilp`-related CFI landing-pad metadata in a file that calls external `foo`/`bar` and has no explicit PLT landing-pad labels. Important configuration is the `.note.gnu.property` payload with vendor `"GNU"`, type `5`, `pr_type 0xc0000000`, and data `0x1 /* CFI_LP */`. Integration role: linker/loader tooling must preserve or interpret the property section correctly when PLT entries are synthesized. Risk: the note encoding is hand-written and alignment-sensitive.
