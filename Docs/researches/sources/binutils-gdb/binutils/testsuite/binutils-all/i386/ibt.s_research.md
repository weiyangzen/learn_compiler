# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/i386/ibt.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/i386/ibt.s`
Purpose: GNU property note advertising x86 IBT. Key symbols/config: same note layout as `i386/empty.s`, but property payload is `0x1`. Integration: tests decoding/reporting of indirect-branch-tracking feature bits. Risks/study: depends on consumers mapping bit `0x1` to IBT rather than showing raw hex only.
