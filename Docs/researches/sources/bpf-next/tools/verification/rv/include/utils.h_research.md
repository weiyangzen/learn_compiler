# Research: sources/bpf-next/tools/verification/rv/include/utils.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rv/include/utils.h`
**Purpose:** shared logging/debug declarations for the RV tool. **Important symbols:** `MAX_PATH`, `debug_msg()`, `err_msg()`, global `config_debug`. **Dependencies/integration:** used heavily by `in_kernel.c` and trace helpers. **Risks/study notes:** global debug flag makes behavior process-wide.
