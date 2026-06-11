# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/extable.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/extable.h`
Purpose: local exception-table format and helper macros used by the unaligned-load selftest. Important symbols/config: `struct exception_table_entry`, `extable_fixup()`, `ARCH_HAS_RELATIVE_EXTABLE`, and `EX_TABLE(_fault, _target)` that emits relative fixup pairs. Integration role: critical bridge between faulting inline asm and the SIGSEGV handler in the test binary. Risks/study notes: relative offsets and section names must match the handler’s expectations exactly.
