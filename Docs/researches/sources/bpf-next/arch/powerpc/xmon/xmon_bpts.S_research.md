# Research: sources/bpf-next/arch/powerpc/xmon/xmon_bpts.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/powerpc/xmon/xmon_bpts.S`
Purpose: reserves the backing storage for xmon software breakpoint trampolines.

Important symbols/configuration: global `bpt_table`; alignment `.align 6` to 64-byte boundary because prefixed instructions cannot cross 64-byte boundaries; size `NBPTS * BPT_SIZE`.

Dependencies/integration: layout constants come from `xmon_bpts.h`; `xmon.c` maps logical breakpoints onto slices of this table and patches original instructions plus trap instructions into it.

Risks: alignment is correctness-critical for prefixed PowerPC instructions; any mismatch with `BPT_SIZE`/`NBPTS` breaks breakpoint indexing.

Study notes: tiny file, but central to how xmon single-steps patched instructions safely.
