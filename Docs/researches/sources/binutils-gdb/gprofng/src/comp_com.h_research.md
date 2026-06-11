# Research: sources/binutils-gdb/gprofng/src/comp_com.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/comp_com.h`
This header specifies the `.compcom` binary section format emitted by compilers and consumed by analysis tools. ABI-relevant pieces are `compcomhdr`, `compmsg`, the large `COMPMSG_ID` enum namespace grouped by feature area, and `COMPCLASS_ID` visibility bits used for filtering commentary display. Dependencies are minimal (`sys/types.h`, `nl_types.h`), but the file is integration-critical because both producers and consumers must agree on enum values, record layouts, and parameter conventions. Main risks are wire-format compatibility and enum growth: comments note that the section size is derived structurally, so changing struct fields or message semantics has direct interoperability impact.
