# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-3.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-3.s`
Purpose: tests unwind/CFI state across section switches and interleaved procedures. `foo` starts in `.text`, `bar` appears in `.text.bar`, then `foo` resumes back in `.text` before its `.cfi_endproc`. Integration role is CFI context management across section changes. Risk is mismatching unwind state between open procedures.
