# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/bmi.c

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/bmi.c`
- Purpose: implementation of the Bootloader Messaging Interface used before normal firmware runtime is active.
- Important symbols/config: `ath10k_bmi_start/done` gate one-time BMI use via `ar->bmi.done_sent`; core operations are target-info fetch, memory/register read-write, code execution, LZ stream/data download, fast firmware download, and app-start programming. `ath10k_hif_exchange_bmi_msg()` is the transport abstraction used everywhere.
- Dependencies/integration: depends on `bmi.h` protocol structs, `hif.h` transport, and ath10k core state/hardware params. This is a boot-phase layer; once `BMI_DONE` is sent, later calls reject with `-EBUSY`.
- ABI/binary-facing details: commands are little-endian on wire; memory transfers are chunked to `BMI_MAX_DATA_SIZE` or `BMI_MAX_LARGE_DATA_SIZE`, with 4-byte rounding requirements for some paths. `ath10k_bmi_fast_download()` handles tail padding explicitly and reopens a fake LZ stream to flush target caches.
- Risks/study notes: command availability is stateful and irreversible after `BMI_DONE`. SDIO has a special `TARGET_VERSION_SENTINAL` path, so not all transports behave identically. Pointer arithmetic on `void *buffer` is used repeatedly; acceptable in kernel/GNU C, but worth noting when porting ideas elsewhere.
