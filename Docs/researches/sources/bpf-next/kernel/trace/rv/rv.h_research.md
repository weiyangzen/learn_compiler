# Research: sources/bpf-next/kernel/trace/rv/rv.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/rv.h`
Purpose/integration: private RV core header shared by `rv.c` and reactor code.  
Symbols/config/deps: defines `struct rv_interface`, tracefs helper macros, `MAX_RV_MONITOR_NAME_SIZE`, `MAX_RV_REACTOR_NAME_SIZE`, `DEFINE_FREE(rv_remove, ...)`, and declarations for monitor/container/reactor helpers.  
Risks/study notes: conditional inline stubs for reactor support keep call sites simple when `CONFIG_RV_REACTORS` is off.
