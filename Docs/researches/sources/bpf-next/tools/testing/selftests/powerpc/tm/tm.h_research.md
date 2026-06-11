# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm.h`
Purpose: central TM helper header for the PowerPC selftests. Important symbols: feature probes `have_htm()`/`have_htm_nosc()`, synthetic-HTM detector `htm_is_synthetic()`, failure-class helpers (`failure_is_*`), and `tcheck*()` wrappers. Dependencies: `asm/tm.h`, `utils.h`, `reg.h`, and compiler builtins like `__builtin_get_texasr[u]()`. Integration role: common semantic vocabulary for TM tests across the subset. Risks/study notes: `htm_is_synthetic()` intentionally retries because failure-persistent can be misleading; many tests rely on these helpers to classify aborts, so mistakes here would fan out widely.
