# Research: sources/bpf-next/arch/alpha/include/asm/bug.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/bug.h`
- Purpose: Alpha `BUG()` implementation using PAL bugcheck.
- Important symbols/config: `BUG()` emits `call_pal PAL_bugchk` followed by encoded line/file metadata; `HAVE_ARCH_BUG`.
- Dependencies: `<asm/pal.h>`, generic bug infrastructure.
- Integration role: architecture-specific fatal assertion path used by generic kernel BUG handling.
- Risks: embeds `__FILE__` and `__LINE__` directly in the instruction stream/data, which is toolchain/layout sensitive; comment notes `.gprel32` is unsafe for modules.
- Study notes: compact file, but it shows how Alpha surfaces debug metadata to firmware-level trap machinery.
