# Research: sources/binutils-gdb/gdb/features/or1k-linux.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/or1k-linux.xml`
Top-level Linux OR1K target description that includes only `or1k-core.xml` while tagging architecture and OSABI. Its role is to distinguish Linux from bare-metal OR1K without changing the register file. Risk is therefore selection ambiguity rather than register-layout ambiguity.
