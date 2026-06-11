# Research: sources/binutils-gdb/include/fopen-vms.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/fopen-vms.h`
Purpose: VMS-specific fopen mode abstraction. Important symbols: binary modes append `",rfm=udf,rat=none"` to request unformatted records, while text modes remain plain. Integration role: lets generic code request binary/text intent without embedding VMS syntax. Risk: consumers must treat these as opaque mode strings; concatenating or inspecting them like standard C mode strings is unsafe.
