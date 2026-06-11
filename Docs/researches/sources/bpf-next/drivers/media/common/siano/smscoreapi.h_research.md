# Research: sources/bpf-next/drivers/media/common/siano/smscoreapi.h

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smscoreapi.h`
- Public ABI/header for the Siano core: defines firmware filenames, device/mode/message enums, wire-message structs, statistics structs, GPIO config ABI, callback typedefs, and the central runtime objects `smscore_device_t`, `smscore_client_t`, and `smscore_buffer_t`.
- Integration hinges on `sendrequest_t`/`onresponse_t` callback contracts and fixed message IDs like `DVBT_BDA_CONTROL_MSG_ID`; study the layout-sensitive structs (`sms_msg_hdr`, `sms_version_res`, `sms_firmware`, stats structs) because they are effectively device protocol ABI, and note small quality issues like the misspelled `SMS_PROTOCOL_MAX_RAOUNDTRIP_MS` and the typo `propsed_mac` in another header using similar style.
