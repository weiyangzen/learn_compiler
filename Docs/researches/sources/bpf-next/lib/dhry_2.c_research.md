# Research: sources/bpf-next/lib/dhry_2.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dhry_2.c`
- Purpose: second half of the Dhrystone benchmark procedures and functions.
- Important symbols: `Func_3`, `Proc_6`, `Proc_7`, `Proc_8`, `Func_1`, `Func_2`.
- Dependencies/configuration: only includes `"dhry.h"` and `<linux/string.h>`.
- Integration role: supplies the small arithmetic/control-flow kernels called from `dhry()` in `dhry_1.c`; updates globals such as `Int_Glob` and `Ch_1_Glob` as part of the benchmark’s prescribed state transitions.
- Risks/study notes: code is intentionally branchy and repetitive to preserve benchmark distribution characteristics; comments document expected execution counts and values, which are useful when auditing correctness.
