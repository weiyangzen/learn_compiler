# Research: sources/bpf-next/arch/powerpc/platforms/powernv/copy-paste.h

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/copy-paste.h`
- Purpose: Thin inline wrappers for Power ISA copy/paste instructions used by VAS-style data movement.
- Important symbols/config: `vas_copy()` emits `PPC_COPY`; `vas_paste()` emits `PPC_PASTE`, then reads CR0 with `mfocrf` and returns masked status bits.
- Dependencies/integration: relies on opcode macros from `<asm/ppc-opcode.h>` and CR layout from `<asm/reg.h>`; intended as ABI-close helpers for other PowerNV/VAS code.
- Risks/study notes: no validation is done on pointers or offsets; `vas_copy()` always returns `0`, while `vas_paste()` exposes raw CR status semantics. The CR0 masking comment is the main contract clue.
