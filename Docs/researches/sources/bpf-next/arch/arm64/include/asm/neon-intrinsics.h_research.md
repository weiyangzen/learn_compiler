# Research: sources/bpf-next/arch/arm64/include/asm/neon-intrinsics.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/neon-intrinsics.h`
- Purpose: makes ARM NEON intrinsics usable in kernel code despite kernel-specific integer typedefs and tool quirks.
- Key symbols/config: redefines `__INT64_TYPE__` / `__UINT64_TYPE__` so `stdint`-derived Neon types match kernel `u64/s64`, skips `<arm_neon.h>` under `__GENKSYMS__`, and suppresses a clang pointer-type warning.
- Integration/risk/study: build/toolchain-facing rather than runtime logic; intended to keep NEON intrinsics compatible with kernel type conventions and symbol generation.
