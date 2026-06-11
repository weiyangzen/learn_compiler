# Research: sources/bpf-next/tools/verification/rv/src/in_kernel.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rv/src/in_kernel.c`
**Purpose:** core userspace control plane for in-kernel RV monitors: discovery, enable/disable, reactor switching, and optional live trace consumption. **Important symbols:** global config flags (`config_has_id`, `config_is_container`, `config_my_pid`, `config_trace`, reactors), monitor lookup helpers `__ikm_read_enable()` and `__ikm_find_monitor_name()`, descriptor/reactor helpers, trace callbacks `ikm_event_handler()`/`ikm_error_handler()`, `ikm_list_monitors()`, `ikm_run_monitor()`. **Dependencies/integration:** built on `tracefs` and `tep` APIs, reading `rv/*` tracefs files and enabling monitor event streams. **Risks/study notes:** matching monitor names with `strstr()` can accept partial names; several string operations assume delimiters exist (`strstr(desc, "\n")`, etc.); global config is not reset between runs; there is at least one visible format-string bug (`%d` used for `curr` pointer in an error path).
