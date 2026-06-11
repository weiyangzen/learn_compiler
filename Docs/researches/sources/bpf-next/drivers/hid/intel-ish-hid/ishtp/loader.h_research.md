# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/loader.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/loader.h`
Purpose: firmware-loader protocol definitions, constants, manifest layout, and loader capability/address values. Important symbols: `union loader_msg_header`, query/fragment/start request/ack structs, `FRAGMENT_MAX_NUM`, `LOADER_MSG_SIZE`, timeout/retry constants, `ISHTP_SUPPORT_CAP_LOADER`, and manifest structs/signature.

Dependencies/integration: binary protocol contract used by `loader.c` and referenced from HBM startup. Risks/study notes: this is ABI-sensitive packed/endian-aware message design; `FRAGMENT_MAX_NUM` is derived from IPC payload size minus ISHTP header, so changes to transport framing would cascade here.
