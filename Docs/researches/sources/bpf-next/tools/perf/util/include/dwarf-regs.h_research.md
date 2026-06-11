# Research: sources/bpf-next/tools/perf/util/include/dwarf-regs.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/include/dwarf-regs.h`
- Purpose: central DWARF register mapping API for perf annotation/unwind features across architectures.
- Important symbols: fallback ELF machine constants, `EM_HOST`/`EF_HOST` selection by host compiler target, sentinel pseudo-registers `DWARF_REG_PC` and `DWARF_REG_FB`, and a large set of mapping helpers guarded by `HAVE_LIBDW_SUPPORT`.
- Dependencies: `annotate.h`, `<elf.h>`, libdw-enabled builds, and architecture-specific register-number conventions.
- Integration role: abstracts conversions between perf register numbers, textual register names, ELF machine IDs, and DWARF register numbers; also exposes `get_powerpc_regs()` for instruction annotation support.
- Risks: host-architecture detection is compile-time only; unsupported or newly added architectures fall back to `EM_NONE`; non-libdw builds silently return `-1`/no-op for some helpers.
- Study notes: the API boundary is here, but architecture-specific mapping tables live elsewhere; the `flags` parameter matters for ABI-sensitive targets like CSKY.
