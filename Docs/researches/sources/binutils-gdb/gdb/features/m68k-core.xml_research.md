# Research: sources/binutils-gdb/gdb/features/m68k-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/m68k-core.xml`
Simple ColdFire core-register feature: `d0`-`d7`, address registers `a0`-`a5`, `fp`, `sp`, plus `ps` and `pc`. It depends only on `gdb-target.dtd` and uses pointer typing for address-like registers. Risk/study point is that the feature name is `org.gnu.gdb.coldfire.core`, so this is a ColdFire-oriented subset rather than a full generic m68k architectural description.
