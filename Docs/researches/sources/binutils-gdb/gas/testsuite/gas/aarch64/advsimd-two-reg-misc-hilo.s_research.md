# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-two-reg-misc-hilo.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-two-reg-misc-hilo.s`
Validates two-register miscellaneous hi/lo AdvSIMD forms such as `xtn`/`xtn2`, saturating narrows, FP convert narrow/widen, `shll`/`shll2`, and `fcvtxn`/`fcvtxn2`. The important configuration is the low-half vs high-half split (`...2` variants) and width transitions (`h<-s`, `s<-d`, etc.); integration role is parser/encoder coverage for cross-width vector ops, and the study note is that high-half forms are encoded as distinct classes rather than mere aliases.
