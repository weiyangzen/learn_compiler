# Research: sources/bpftrace/tests/include/libbpf-usdt/usdt.h

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/include/libbpf-usdt/usdt.h`
- Purpose: vendored single-header USDT macro library copied from upstream `libbpf/usdt`; defines zero-overhead tracepoint/semaphore macros and emits STAPSDT ELF notes.
- Important symbols/configuration: public macros `USDT`, `USDT_WITH_SEMA`, `USDT_IS_ACTIVE`, `USDT_DEFINE_SEMA`, `USDT_DECLARE_SEMA`, `USDT_WITH_EXPLICIT_SEMA`, `USDT_SEMA_IS_ACTIVE`; tunables `USDT_ARG_CONSTRAINT` and `USDT_NOP`; implementation macros build `.note.stapsdt`, `.probes`, and `.stapsdt.base` sections.
- Dependencies: compiler inline assembly, ELF/linker semantics, architecture macros (`__powerpc__`, `__arm__`, `__loongarch__`, `__LP64__`, etc.), C/C++ varargs support, and C++ template-based signedness detection for argument metadata.
- Integration role: ABI-relevant fixture/header for tests that need real USDT note/semaphore behavior compatible with BPF-based tracers.
- Risks/study notes: highly macro- and ABI-sensitive; supports up to 12 arguments via generated dispatcher macros; semaphore visibility/relocation limits are explicitly documented; the `USDT_WITH_EXPLICIT_SEMA` `__VA_OPT__` branches are worth double-checking because they are arranged differently from the earlier macro patterns.
