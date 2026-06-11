# Research: sources/binutils-gdb/config/bootstrap-asan.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-asan.mk`
Purpose: enable AddressSanitizer in later bootstrap stages.

Important symbols/configuration: exports `ASAN_OPTIONS=detect_leaks=0:use_odr_indicator=1`, appends `-fsanitize=address` to `STAGE2_CFLAGS`/`STAGE3_CFLAGS`, and sanitizer-specific `POSTSTAGE1_LDFLAGS` with `-static-libasan` and `-B` library search prefixes. Dependencies: libsanitizer build products in prior stage directories, ASan-capable compiler/host. Integration role: turns bootstrap into an ASan-instrumented self-check. Risks/study notes: hard-coded stage-relative library paths are brittle; LeakSanitizer is intentionally disabled to avoid bootstrap noise.
