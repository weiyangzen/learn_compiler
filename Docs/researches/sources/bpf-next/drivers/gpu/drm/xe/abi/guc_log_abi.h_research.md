# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_log_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_log_abi.h`
Specifies the in-memory GuC log buffer layout and per-buffer state coordination between firmware and host. The key data structure is `struct guc_log_buffer_state` with read/write/sample pointers, wrap offset, and flags like `GUC_LOG_BUFFER_STATE_FLUSH_TO_FILE`; it depends on `<linux/types.h>`. Integration role is host-side log draining/ack logic for event, crash-dump, and state-capture buffers; risk is overflow/loss if the host mishandles half-buffer flush protocol or ignores wrap semantics.
