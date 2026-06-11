# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi.c`
- Purpose: generic HFI control layer implementing core/session state machines, synchronous wait/completion handling, and dispatch into lower-level `struct hfi_ops`.
- Important symbols: `hfi_core_{init,deinit,suspend,resume}()`, `hfi_session_{create,init,start,stop,abort,load_res,unload_res,get_property,set_property,process_buf}()`, and `hfi_create()/destroy()/reinit()`.
- Dependencies/integration: mediates between Venus core/session objects and transport-specific HFI backend (`venus_hfi_*`); uses completions and state enums from `hfi.h` to make asynchronous firmware messaging look synchronous to higher layers.
- Risks/study notes: state validation is strict and version-aware; nearly every entry point short-circuits on `sys_error`, so fatal-error recovery behavior depends heavily on this file’s guards.
