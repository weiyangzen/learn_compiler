# Research: sources/bpf-next/drivers/block/drbd/Kconfig

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/drbd/Kconfig`
- Purpose: Kconfig entry for DRBD replicated block device support and optional fault injection.
- Important symbols/config: `BLK_DEV_DRBD` is tristate and depends on `PROC_FS && INET`; it selects `LRU_CACHE` and `CRC32`. `DRBD_FAULT_INJECTION` adds runtime fault injection controls through `/sys/module/drbd/parameters/...`.
- Dependencies: networking and procfs are mandatory; authentication support is documented as requiring `CRYPTO_HMAC` plus a hash algorithm, but not auto-selected here.
- Integration role: gates compilation of the DRBD object set and optional test instrumentation.
- Risks: fault injection can simulate metadata/data read-write failures and corruption, so test-only builds can materially alter runtime behavior.
- Study notes: the help text is operationally important because it documents roles, dual-primary expectations, cluster-manager dependency, and the fault mask interface.
