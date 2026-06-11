# Research: sources/bpf-next/include/linux/instrumented.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/instrumented.h`
Purpose: generic wrappers for manual memory-access instrumentation that compiler auto-instrumentation cannot cover.  
Important symbols: read/write/atomic access hooks for KASAN/KCSAN/KMSAN, usercopy hooks, memcpy hooks, and `instrument_get_user`/`instrument_put_user` helpers.  
Dependencies/integration: used in low-level copy/memory primitives and atomic access sites; depends on sanitizer-specific headers.  
Risks/study notes: these wrappers separate before/after phases for usercopy/memcpy, so callers must invoke both sides correctly to keep KMSAN state accurate.
