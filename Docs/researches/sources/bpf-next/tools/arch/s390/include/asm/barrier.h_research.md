# Research: sources/bpf-next/tools/arch/s390/include/asm/barrier.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/s390/include/asm/barrier.h`
- Purpose: s390 tools-side barrier primitives.
- Important symbols and deps: `__ASM_BARRIER` differs by `CONFIG_HAVE_MARCH_Z196_FEATURES`; `mb/rmb/wmb` all use it. Acquire/release helpers are compiler barriers around `READ_ONCE`/`WRITE_ONCE`.
- Integration/risk/study notes: unlike some arches, SMP acquire/release here are not CPU-fence instructions. The distinction between device-ordering barrier and compiler-only acquire/release is important.
