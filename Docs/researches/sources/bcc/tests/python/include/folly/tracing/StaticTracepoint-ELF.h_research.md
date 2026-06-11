# Research: sources/bcc/tests/python/include/folly/tracing/StaticTracepoint-ELF.h

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/include/folly/tracing/StaticTracepoint-ELF.h`
- Purpose: ELF-specific implementation macros for Folly static tracepoints used in USDT fixtures.
- Important symbols/config: architecture-specific `FOLLY_SDT_NOP`, `.note.stapsdt` layout, semaphore section `.probes`, variadic operand templates, `FOLLY_SDT_DEFINE_SEMAPHORE`.
- Dependencies: GCC/Clang inline assembly and ELF targets on x86/aarch64/arm.
- Integration role: emits the actual note metadata that BCC USDT discovery reads.
- Risks/study notes: tightly ABI/toolchain coupled; unsupported architectures hard-error here.
