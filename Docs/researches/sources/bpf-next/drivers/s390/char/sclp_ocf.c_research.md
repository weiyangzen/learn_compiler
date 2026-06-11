# Research: sources/bpf-next/drivers/s390/char/sclp_ocf.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_ocf.c`
- Purpose: receives OCF events and exposes current HMC network and CPC image name via sysfs.
- Important symbols: cached fields `hmc_network` and EBCDIC `cpc_name`, receiver `sclp_ocf_handler()`, exported `sclp_ocf_cpc_name_copy()`, and sysfs attrs `cpc_name` / `hmc_network`.
- Dependencies/integration: uses generic GDS vector/subvector walkers from `sclp.h` and registers for `EVTYP_OCF_MASK`.
- Risks: parsing assumes a specific nested vector layout (`0x9f00` -> `0x9f22` -> `0x81` -> subvectors `1`/`2`); updates are lock-protected but event-driven, so sysfs may expose stale values until the first event arrives.
- Study notes: sysfs emits `KOBJ_CHANGE` on updates via a work item rather than directly in interrupt/event context.
