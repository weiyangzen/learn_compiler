# Research: sources/bpf-next/arch/powerpc/perf/callchain.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/callchain.c`
Purpose: shared PowerPC perf callchain collection for kernel and user entry points.

Important symbols/configuration: `valid_next_sp()` validates frame progression across normal and interrupt stacks; `perf_callchain_kernel()` walks kernel frames, detects interrupt frames via `STACK_FRAME_REGS_MARKER`, and restarts context when crossing them; `perf_callchain_user()` selects 32-bit or 64-bit user walkers.

Dependencies/integration: depends on stack validation helpers, `struct pt_regs`, perf callchain storage APIs, and the per-width implementations declared in `callchain.h`.

Risks: stack walking is conservative and intentionally stores `0` for ambiguous first frames rather than deleting them; kernel interrupt-frame detection is layout-sensitive.

Study notes: this file is the control-plane wrapper; the real user-stack decoding lives in `callchain_32.c` and `callchain_64.c`.
