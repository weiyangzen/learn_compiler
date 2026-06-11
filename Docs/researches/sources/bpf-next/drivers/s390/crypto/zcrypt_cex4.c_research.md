# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_cex4.c

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_cex4.c`
Purpose: AP bus driver for CEX4-CEX8 cards/queues, selecting accelerator/CCA/EP11 behavior, speed indices, sysfs attributes, and message-type handlers. Important symbols: AP ID tables, sysfs groups for CCA (`serialnr`, `mkvps`) and EP11 (`API_ordinalnr`, `FW_version`, `serialnr`, `op_modes`, `mkvps`), `zcrypt_cex4_card_probe/remove`, `zcrypt_cex4_queue_probe/remove`, and module init/exit. Dependencies/integration: binds to `ap_bus`, allocates/registers `zcrypt_card`/`zcrypt_queue`, selects `MSGTYPE50` for accelerators and `MSGTYPE06` variants for CCA/EP11, and pulls adapter metadata from `zcrypt_ccamisc`/`zcrypt_ep11misc`. Risks/study notes: userspace type values intentionally preserve old ABI compatibility even when semantically wrong, sysfs show paths ignore helper return codes and may emit blank/default data, and behavior is split by hardware capability bits rather than only device type.
