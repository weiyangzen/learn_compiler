# Research: sources/binutils-gdb/gas/testsuite/gas/arc/leave_enter.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/leave_enter.s`
Purpose: compact prologue/epilogue register-list syntax coverage. Important symbols/config: `.cpu HS`, many `leave_s`/`enter_s` register sets including ranges and special regs `fp/blink/pcl`. Dependencies: register-list parser and HS code-density encoding. Integration role: important ABI-ish syntax test for compact frame management. Risks/study: set-combination legality is the main edge surface.
