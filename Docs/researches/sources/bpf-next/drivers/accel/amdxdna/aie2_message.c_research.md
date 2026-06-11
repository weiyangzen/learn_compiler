# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_message.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_message.c`
- Purpose: firmware mailbox messaging layer for AIE2. It builds management/exec request payloads, allocates DMA-visible buffers, creates/destroys firmware contexts and channels, maps host buffers, queries telemetry/status/version data, and formats command-list slots.
- Important symbols: `aie2_send_mgmt_msg_wait()`, `aie2_alloc_msg_buffer()/free_msg_buffer()`, context ops `aie2_create_context()/destroy_context()`, query ops (`aie2_query_*`, `aie2_get_runtime_cfg`, `aie2_set_runtime_cfg`), async event registration, CU config `aie2_config_cu()`, execution ops `aie2_execbuf()`, `aie2_cmdlist_single_execbuf()`, `aie2_cmdlist_multi_execbuf()`, and the selectable `legacy_exec_message_ops` vs `npu_exec_message_ops`.
- Dependencies/integration: built on the mailbox layer (`xdna_mailbox_*`), GEM BO address helpers, firmware protocol structs/macros from `aie2_msg_priv.h`, and hardware-context/job objects from the scheduler layer.
- Risks: protocol coupling is very tight; all struct sizes/packing/field encodings must match firmware. Command-list slot filling enforces homogeneous op types inside a chain and has many size checks, but any mismatch in BO payload layout would be catastrophic. Management channel teardown on timeout (`-ETIME`) is aggressive.
- Study notes: `aie2_msg_init()` selects a different message-format vtable depending on `AIE2_NPU_COMMAND` support. Legacy and NPU paths share high-level control flow but differ in chain slot wire format and opcode mapping.
