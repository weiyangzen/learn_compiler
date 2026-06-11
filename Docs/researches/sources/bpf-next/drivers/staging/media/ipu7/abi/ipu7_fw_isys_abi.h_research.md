# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_isys_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_isys_abi.h`
- Purpose: ISYS firmware messaging and stream/capture ABI.
- Important symbols: queue topology macros, stream/send/response enums, MIPI/format enums, `struct ipu7_insys_stream_cfg`, `struct ipu7_insys_buffset`, `struct ipu7_insys_resp`, `struct ipu7_insys_send_queue_token`, stream/capture error enums.
- Dependencies: `ipu7_fw_common_abi.h`.
- Integration role: defines the token payloads queued through syscom by `ipu7-fw-isys.c` and consumed by firmware.
- Risks: the file includes itself (`#include "ipu7_fw_isys_abi.h"`), which is harmless only because of the include guard but is clearly suspicious; queue-count and stream-ID constants drive buffer allocation sizes elsewhere.
- Study notes: `IPU_INSYS_INPUT_MSG_QUEUE + stream_handle` is the central queue-indexing pattern used by the runtime code.
