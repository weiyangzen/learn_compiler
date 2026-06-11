# Research: sources/bpf-next/drivers/firmware/stratix10-rsu.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/stratix10-rsu.c`
- Purpose: Stratix10/Agilex RSU client driver exposing firmware state and control through sysfs (`current_image`, `fail_image`, `state`, `retry_counter`, `dcmf*`, `spt*_address`, writable `reboot_image` and `notify`).
- Important symbols: `struct stratix10_rsu_priv` caches RSU status, DCMF version/status, retry values, and SPT addresses; `rsu_send_msg()` is the synchronous SVC path using `completion` + `mutex`; `rsu_send_async_msg()` wraps the async SVC API with retry/poll/done handling; callbacks decode SMCCC register returns into cached fields.
- Dependencies/integration: built on `linux/firmware/intel/stratix10-svc-client.h` and the Stratix10 service-layer command ABI; probe requests `SVC_CLIENT_RSU`, enables async service use, then preloads firmware state via `COMMAND_RSU_STATUS`, `COMMAND_RSU_DCMF_VERSION`, `COMMAND_RSU_DCMF_STATUS`, `COMMAND_RSU_MAX_RETRY`, and `COMMAND_RSU_GET_SPT_TABLE`.
- Risks/study notes: `stratix10_rsu_remove()` frees the channel but never removes the async client; several probe error paths free the channel and then continue issuing more commands, so later calls can run on a freed channel; later probe failures also miss `stratix10_svc_remove_async_client()`. Sentinels like `INVALID_DCMF_STATUS` and `INVALID_SPT_ADDRESS` gate sysfs reads rather than forcing probe failure.
