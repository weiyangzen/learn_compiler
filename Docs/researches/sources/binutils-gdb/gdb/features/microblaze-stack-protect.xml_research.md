# Research: sources/binutils-gdb/gdb/features/microblaze-stack-protect.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze-stack-protect.xml`
Defines optional MicroBlaze stack-protection registers `rslr` and `rshr`. This is a tiny extension feature meant to be composed onto the base register set. Risk is compatibility: any target claiming this feature must ensure these registers follow the base numbering expected by generated composite descriptions.
