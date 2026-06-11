# Research: sources/binutils-gdb/sim/testsuite/h8300/extl.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/extl.s`
- Purpose/integration: extensive `exts.l`/`extu.l` testing for register and, on `h8sx`, memory operands across indirect, auto-inc/dec, displacement, abs16/abs32, plus `#2` byte-to-long extension forms.
- Important symbols/deps: mutable `.data` fixtures `pos`, `neg`, `pos2`, `neg2`; many blocks intentionally leave transformed memory in place so the following `extu` block has meaningful work; uses CCR macros heavily.
- Risks/study notes: strong integration value because it checks both data mutation and addressing side effects; study the deliberate restore points and “leave the value … so that extu has work to do” comments to follow inter-block state coupling.
