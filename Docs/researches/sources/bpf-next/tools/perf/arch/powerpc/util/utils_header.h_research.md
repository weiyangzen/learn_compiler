# Research: sources/bpf-next/tools/perf/arch/powerpc/util/utils_header.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/utils_header.h`
**Purpose:** Low-level PowerPC header helpers around SPR access and PVR decoding. **Key symbols/config:** `mfspr(rn)` inline asm macro; `SPRN_PVR`, `PVR_VER`, `PVR_REV`. **Dependencies/integration:** used by PowerPC header/cpuid code. **Risks/study notes:** very arch-specific and assumes the toolchain supports the inline asm form.
