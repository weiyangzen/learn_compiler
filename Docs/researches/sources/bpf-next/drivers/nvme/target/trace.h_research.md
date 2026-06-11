# Research: sources/bpf-next/drivers/nvme/target/trace.h

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvme/target/trace.h`
Purpose: declares and defines NVMe target trace events and formatting glue.

Important symbols: `parse_nvme_cmd()` macro routes admin vs NVM vs fabrics based on `opcode` and `qid`; `nvmet_req_init`, `nvmet_req_complete`, and `nvmet_async_event` are the exported trace events. Inline helpers `nvmet_req_to_ctrl_id()` and `__assign_req_name()` derive trace context from `struct nvmet_req`.

Dependencies/integration: pulls in `<linux/nvme.h>`, tracepoint APIs, `nvmet.h`, and the parsers from `trace.c`. `TRACE_INCLUDE_FILE trace` plus `<trace/define_trace.h>` make this a normal Linux tracepoint definition header.

Risks/study notes: `TP_fast_assign` dereferences `req->sq` for `qid` in `nvmet_req_init`, so callers must only trace fully initialized requests. Controller ID printing intentionally emits `_` before admin-queue connect finishes; that limitation is documented in-place.
