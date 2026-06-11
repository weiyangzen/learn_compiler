# Research: sources/bpf-next/arch/openrisc/include/asm/bitops/fls.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/bitops/fls.h`
Purpose: user-facing `fls()` acceleration using `l.fl1` when configured. It integrates directly with generic callers that need highest-set-bit detection.
