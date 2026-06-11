# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/feature-fixups.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/feature-fixups.h`
Purpose: imported kernel macro set for feature-dependent alternate instruction sections and fixup tables. Important symbols/config: `BEGIN/END_*_FTR_SECTION*`, `ALT_*`, `CHECK_ALT_SIZE`, `ASM_FTR_IF*`, plus special fixup sections for STF/flush/nospec/BTB. Integration role: mostly infrastructure for the local `ppc_asm.h`; only a subset is likely exercised by this selftest. Risks/study notes: very config-heavy and assumes kernel-style feature symbols exist; easy to break if pared down too aggressively.
