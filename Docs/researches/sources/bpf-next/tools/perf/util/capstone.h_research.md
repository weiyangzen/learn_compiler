# Research: sources/bpf-next/tools/perf/util/capstone.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/capstone.h`
- Purpose: public declaration layer for the Capstone integration, with compile-time stubs when Capstone support is absent.
- Important symbols/config: prototypes for `capstone__fprintf_insn_asm`, `symbol__disassemble_capstone`, `symbol__disassemble_capstone_powerpc`; `HAVE_LIBCAPSTONE_SUPPORT` gating.
- Dependencies: standard integer/stdio types plus forward declarations for perf types.
- Integration role: lets callers invoke disassembly uniformly without scattering `#ifdef HAVE_LIBCAPSTONE_SUPPORT`.
- Risks: stubbed builds silently return `-1`, so callers must handle fallback paths correctly.
- Study notes: the header exposes only high-level entry points; Capstone handle management stays private in `capstone.c`.
