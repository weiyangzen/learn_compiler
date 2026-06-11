# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n32b.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n32b.s`
n32 mixed-mode object: `f1` uses `.option pic0` call to local `f3`; `f2` builds GP from `%gp_rel(f2)` and accesses external funcs/data with `%call16`/`%got_disp`; data section references external objects. Role is dense relocation coverage. Risk: GP reconstruction math.
