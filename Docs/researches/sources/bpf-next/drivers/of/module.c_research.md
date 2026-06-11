# Research: sources/bpf-next/drivers/of/module.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/module.c`
- Purpose: module auto-loading helpers derived from DT modalias strings.
- Important symbols/config: `of_modalias()` builds `of:N...T...C...` strings from node name/type/compatible list; `of_request_module()` allocates the exact buffer and calls `request_module()`.
- Dependencies/integration: uses OF string/property iteration helpers and standard module loader APIs.
- Risks/study notes: spaces in compatible strings are normalized to underscores; size handling is careful because `snprintf(NULL, 0, ...)` is used to compute allocation length first.
