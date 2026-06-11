# Research: sources/bpf-next/tools/perf/arch/arm64/util/unwind-libunwind.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/unwind-libunwind.c`
- Purpose: arm64 libunwind register-ID adapter.
- Important symbols: `LIBUNWIND__ARCH_REG_ID()`.
- Dependencies: optionally libunwind/perf regs/unwind headers when not building remote-unwind mode; always uses debug/error conventions via return codes.
- Integration role: trivial identity mapping because perf and libunwind arm64 register numbering align.
- Risks/study notes: validates against `PERF_REG_ARM64_EXTENDED_MAX`; naming is uppercase macro-style, likely matching build-time wrapper expectations.
