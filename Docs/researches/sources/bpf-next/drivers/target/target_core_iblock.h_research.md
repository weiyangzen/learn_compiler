# Research: sources/bpf-next/drivers/target/target_core_iblock.h

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_iblock.h`
- Purpose: IBLOCK backend constants and private data structures.
- Important symbols/configuration: `IBLOCK_VERSION`, `IBLOCK_MAX_CDBS`, `IBDF_HAS_UDEV_PATH`, `IBD_PLUGF_PLUGGED`; `struct iblock_req` carries completion/error accounting; `struct iblock_dev_plug` wraps a block-layer plug; `struct iblock_dev` stores block-device state, bioset, open file, access-mode flags, and per-CPU plug array around the embedded `se_device`.
- Dependencies: includes block-layer headers and `target_core_base.h`; layout is consumed directly by `target_core_iblock.c`.
- Integration role: backend-private state carrier for the IBLOCK transport.
- Risks: `ibd_plug` is sized per CPU, so callers depend on the “one work item per CPU per device” assumption documented in `iblock_plug_device()`. `ibd_exclusive` defaults true, affecting how the backend claims block devices.
- Study notes: `iblock_req` uses both `refcount_t` and `atomic_t`, matching the multi-bio completion model in the implementation.
