# Research: sources/bpf-next/tools/verification/rv/include/rv.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rv/include/rv.h`
**Purpose:** shared RV tool definitions. **Important symbols:** `MAX_DESCRIPTION`, `MAX_DA_NAME_LEN`, `struct monitor`, `should_stop()`. **Dependencies/integration:** used across monitor listing/running and trace helpers. **Risks/study notes:** `struct monitor` is a fixed-size transport struct; names/descriptions longer than limits will be truncated by callers.
