# Research: sources/binutils-gdb/config/bootstrap-ubsan.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-ubsan.mk`
Purpose: enable UndefinedBehaviorSanitizer for stage2/stage3 bootstrap.

Important symbols/configuration: adds `-fsanitize=undefined -DUBSAN_BOOTSTRAP` to compile flags and static UBSan linkage/search paths in `POSTSTAGE1_LDFLAGS`. Dependencies: libsanitizer UBSan artifacts from previous stage. Integration role: sanitizer-based bootstrap validation variant. Risks/study notes: like ASan variant, depends on hard-coded relative stage library layout.
