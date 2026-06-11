# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-gsym.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-gsym.s`
Branch-to-global-symbol farcall test where `bar_gsym` is placed almost at the branch range limit. The comment states no veneer should be inserted for `JUMP26` to a global symbol because veneer clobbers `IP0/IP1`. Integration role is policy testing for non-call long jumps. Risk/study: the huge `.skip` is essential.
